# Check specialization in the caller's workload

Choose one example and save it as `inference.jl` in a project with
BenchmarkTools. Run `julia --startup-file=no --project=. inference.jl`
in a fresh process. Inspect specializations created by ordinary calls
before running compiler diagnostics or benchmarks. Julia can compile
additional method instances for the diagnostic or the benchmark itself.

## Separate a field's type from its elements

A concrete return type can hide a costly loop. Here every counter
returns an `Int`. Read past the return type in `@code_warntype`. Check
the inferred type of `v` and the comparison with zero. Change one
storage choice at a time.

```julia
using BenchmarkTools, InteractiveUtils, Random

struct Samples{A<:AbstractVector}
    values::A
end

function count_positive(batch)
    n = 0
    for v in batch.values
        if v > 0
            n += 1
        end
    end
    return n
end

count_repacked(batch) = count_positive(Samples(batch.values))

x = randn(Xoshiro(42), 4096)
hidden = Samples{AbstractVector{Float64}}(x)
known = Samples(x)
boxed = Samples(Vector{Real}(x))
@assert known.values === hidden.values === x
for batch in (hidden, known, boxed)
    @show fieldtype(typeof(batch), :values) eltype(batch.values)
    @assert count_positive(batch) === count_repacked(batch) === count(>(0), x)
    @code_warntype count_positive(batch)
    display(@benchmark count_positive($batch))
    display(@benchmark count_repacked($batch))
end
```

- In `hidden` the [field](https://docs.julialang.org/en/v1/manual/performance-tips/#Avoid-fields-with-abstract-type)
  hides the actual vector type. Reconstructing the wrapper lets the
  kernel dispatch on a concrete field type. It reuses the original vector.
  Compare the cost of that boundary with preserving the type in `known`
  from the start.
- In `boxed` the field type `Vector{Real}` is concrete but its
  [element type](https://docs.julialang.org/en/v1/manual/performance-tips/#man-performance-abstract-container)
  is abstract. Rebuilding the wrapper leaves the elements unchanged.
  Even with a zero allocation estimate for the warmed loop, dynamic
  dispatch on each element can be expensive.

The benchmark assumes the caller already has the input. If converting a
container, time that conversion too. Check whether mixed types, precision
or shared storage must be preserved before changing the representation.

## Pass a callable through a loop

Julia [can avoid specializing](https://docs.julialang.org/en/v1/manual/performance-tips/#Be-aware-of-when-Julia-avoids-specializing)
on a function passed to another method. Here each column calls `sum`
with a function selected from a vector. Try a type parameter on the
method that owns the loop.

```julia
using BenchmarkTools, InteractiveUtils, Random

function column_totals(f, x)
    total = 0.0
    for col in eachcol(x)
        total += sum(f, col)
    end
    return total
end

function typed_column_totals(f::F, x) where {F}
    total = 0.0
    for col in eachcol(x)
        total += sum(f, col)
    end
    return total
end

ops = Function[abs2, abs]
x = rand(Xoshiro(42), 32, 512)
for op in ops
    @assert isequal(column_totals(op, x), typed_column_totals(op, x))
end

display(collect(Base.specializations(@which column_totals(abs2, x))))
display(collect(Base.specializations(@which typed_column_totals(abs2, x))))

display(@benchmark column_totals($ops[1], $x))
display(@benchmark typed_column_totals($ops[1], $x))
display(@benchmark column_totals($(ops[1]), $x))
display(@benchmark typed_column_totals($(ops[1]), $x))
```

- Compare signatures for `Matrix{Float64}`. Look for `Function` or the
  concrete callable types. The output of `Base.specializations` is internal
  and can vary between Julia releases. The number of method instances
  alone cannot tell you how much time the caller spends on dispatch.
- To see what a diagnostic can change, run through the first two displays
  in another fresh process. Run `@code_warntype column_totals(abs2, x)`,
  repeat the first display and check for a new signature with both
  `typeof(abs2)` and `Matrix{Float64}`.
- In the first pair, `$ops[1]` performs the lookup during the measurement.
  The element type `Function` leaves the callable unknown to inference.
  In the second pair, `$(ops[1])` supplies the selected function up front.
  That change can hide the cost the caller actually pays.
- Compare allocations and median time within each pair. Repeat with two
  long columns in place of many short ones. Keep the type parameter if it
  improves the actual workload enough to justify additional compilation.
  If the caller always uses the same operation, consider storing it in a
  field that preserves its concrete type.

## Keep varying values out of types

A type parameter can already carry a value such as the rank `N` of
`AbstractArray{T,N}`. A helper can receive `Val(N)` in that case.
A prefix length read from data varies at runtime. Passing it through
[`Val`](https://docs.julialang.org/en/v1/manual/performance-tips/#man-performance-value-type)
can create a new specialization for each length and still require dynamic
dispatch.

```julia
using BenchmarkTools, InteractiveUtils, Random

prefix(x, n) = sum(view(x, 1:n))
prefix_for_width(x, ::Val{N}) where {N} = sum(view(x, 1:N))
prefix_via_val(x, n) = prefix_for_width(x, Val(n))

function varying_widths(f, x, widths)
    s = 0.0
    for width in widths
        s += f(x, width)
    end
    return s
end

x = rand(Xoshiro(42), 256)
widths = collect(0:31)
@assert all(n -> isequal(prefix(x, n), prefix_via_val(x, n)), widths)
@assert varying_widths(prefix, x, widths) == varying_widths(prefix_via_val, x, widths)

display(collect(Base.specializations(@which prefix(x, 1))))
display(collect(Base.specializations(@which prefix_for_width(x, Val(1)))))
@code_warntype prefix_via_val(x, 1)
display(@benchmark varying_widths(prefix, $x, $widths))
display(@benchmark varying_widths(prefix_via_val, $x, $widths))
```

Inspect the inferred type of `Val(n)` inside the wrapper and the return type
of the call that consumes it. The benchmark covers a batch of lengths already
seen during warmup. To check the cost of seeing them for the first time,
time one batch in a fresh process per variant before the assertions, using
`@time @eval varying_widths(prefix, x, widths)` or the `prefix_via_val` variant.
