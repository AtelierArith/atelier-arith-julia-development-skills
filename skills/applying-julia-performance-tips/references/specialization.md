# Check specialization in the caller's workload

Choose one example and save it as `inference.jl` in a
[project with BenchmarkTools](../SKILL.md#reuse-a-benchmark-project).
Run `julia --startup-file=no --project=. inference.jl`
in a fresh process. Inspect specializations created by ordinary calls
before running compiler diagnostics or benchmarks. Julia can compile
additional method instances for the diagnostic or the benchmark itself.

| Observation | What to check |
| --- | --- |
| A loop reads a global setting | [Read it once or on every iteration](#read-a-changing-global-once-per-call) |
| A counter returns `Int` but dispatches inside the loop | [Field type and element type](#separate-a-fields-type-from-its-elements) |
| The input contains `missing` | [The type after skipping `missing`](#follow-a-small-union-through-a-branch) |
| A stored constructor appears as `DataType` | [`Type{T}` for the conversion target](#preserve-a-type-stored-as-a-callable) |
| A method passes a function to a helper | [Specialization in the caller](#pass-a-callable-through-a-loop) |
| Arguments are splatted into a call | [Mixed types and `Vararg` length](#keep-mixed-arguments-when-specializing-on-length) |
| A size read at runtime becomes a type parameter | [The cost of `Val`](#keep-varying-values-out-of-types) |
| A running total changes type | [The first update and the empty case](#keep-the-accumulator-type-stable) |

## Read a changing global once per call

For a setting that stays fixed during one operation, pass it into the
kernel as an argument. Measure the caller too. Here all three callers
read a global setting. Only the first reads an untyped global for every
element.

```julia
using BenchmarkTools, InteractiveUtils, Random

gain = 1.5
global typed_gain::Float64 = gain

scale_one(v) = gain * v
scale_typed(v) = typed_gain * v
per_element!(out, x) = (out .= scale_one.(x))
typed_setting!(out, x) = (out .= scale_typed.(x))
scale_into!(out, x, g) = (out .= g .* x)
at_entry!(out, x) = scale_into!(out, x, gain)

x = rand(Xoshiro(42), 4096)
out = similar(x)
for g in (1.5, -0.25)
    global gain = g
    global typed_gain = g
    for f in (per_element!, typed_setting!, at_entry!)
        fill!(out, NaN)
        @assert f(out, x) === out
        @assert isequal(out, g .* x)
    end
end
@code_warntype scale_one(first(x))
@code_warntype scale_typed(first(x))
@code_warntype at_entry!(out, x)
@code_warntype scale_into!(out, x, gain)

for f in (per_element!, typed_setting!, at_entry!)
    @show f
    display(@benchmark $f($out, $x))
end
```

The checks start each call with `NaN` in every output slot. The timed
calls overwrite all slots, so they can reuse the vector without a reset.

In `@code_warntype`, compare the multiplication in `scale_one` with the
one in `scale_typed`. Look for `Any` in both `scale_one` and `at_entry!`.
The latter can dispatch just once and run a specialized loop in `scale_into!`.
Using `@benchmark scale_into!($out, $x, $gain)` would supply the concrete
type up front and skip the global lookup.

When a global binding is necessary and its type is fixed, a
[typed global](https://docs.julialang.org/en/v1/manual/variables-and-scoping/#man-typed-globals)
can expose that type to inference. Each assignment converts to the
declared type and may round or fail. Reading the value once changes
behavior if updates must be visible during the loop.

## Separate a field's type from its elements

A concrete return type can hide a costly loop. Here every counter
returns an `Int`. Read past the return type in `@code_warntype`. Check
the inferred type of `v` and the comparison with zero. Change one
storage choice at a time.

```julia
using BenchmarkTools, InteractiveUtils, Random, Test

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

function count_float64(batch)
    n = 0
    for entry in batch.values
        v = entry::Float64
        if v > 0
            n += 1
        end
    end
    return n
end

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

@assert count_float64(boxed) === count_positive(boxed)
@code_warntype count_float64(boxed)
display(@benchmark count_float64($boxed))

mixed = Samples(Real[1.0, 2.0f0])
@assert count_positive(mixed) == 2
@test_throws TypeError count_float64(mixed)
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
- If every element is guaranteed to be a `Float64`, compare
  `count_float64(boxed)` with `count_positive(boxed)`. The
  [assertion](https://docs.julialang.org/en/v1/manual/performance-tips/#Annotate-values-taken-from-untyped-locations)
  in `v = entry::Float64` checks the value before the comparison.
  Inspect the types of `entry` and `v` in `@code_warntype`. The loop
  reads a `Real` and compares a `Float64`.
  In `mixed`, the `Float32` triggers a `TypeError`. Keep the generic
  path for callers that can supply other types.
- A [typed local](https://docs.julialang.org/en/v1/manual/types/#Type-Declarations)
  such as `v::Float64 = entry` converts on assignment. This can change
  the count. For example, `big"1e-500"` is positive, but converting
  it to `Float64` gives zero.

The benchmark assumes the caller already has the input. If converting a
container, time that conversion too. Check whether mixed types, precision
or shared storage must be preserved before changing the representation.

## Follow a small union through a branch

Find the original index of the first positive value, or `nothing` if
there is no match. Compare how the compiler handles
[`missing`](https://docs.julialang.org/en/v1/manual/missing/#Arrays-With-Missing-Values)
in vectors with the same values and different element types.

```julia
using BenchmarkTools, InteractiveUtils, Test

function first_positive(xs)
    for i in eachindex(xs)
        x = xs[i]
        ismissing(x) && continue
        x > 0 && return i
    end
    return nothing
end

using_indices(xs) = findfirst(>(0), skipmissing(xs))
by_branch(x) = ismissing(x) ? false : x > 0
by_method(::Missing) = false
by_method(x) = x > 0

values = Union{Missing,Float64}[missing, -1, missing, 2]
@test first_positive(values) === using_indices(values) === 4
@test findfirst(>(0), collect(skipmissing(values))) === 2
@test first_positive([missing]) === using_indices([missing]) === nothing

xs = Vector{Union{Missing,Float64}}(missing, 4096)
xs[2:2:end] .= -1.0
xs[end] = 1.0
wide = Vector{Any}(xs)
@test first_positive(xs) === first_positive(wide) === using_indices(xs) === 4096
@code_warntype first_positive(xs)
@code_warntype first_positive(wide)
display(@benchmark first_positive($xs))
display(@benchmark first_positive($wide))
display(@benchmark using_indices($xs))
display(@code_typed by_branch(1.0))
display(@code_typed by_branch(missing))
for f in (by_branch, by_method)
    @test findfirst(f, xs) === 4096
    @show f
    display(@benchmark findfirst($f, $xs))
end
```

- Julia can infer `Union{Nothing,Int}` for both calls to `first_positive`.
  Inspect `x` at the comparison with zero. For `xs`, Julia can narrow
  the type to `Float64` after skipping `missing`. For `wide`, the type
  can remain `Any`. Compare timings even if both trials report zero
  allocations.
- [`skipmissing`](https://docs.julialang.org/en/v1/manual/missing/#Skipping-Missing-Values)
  lets `findfirst` return the original index. Collecting the remaining
  values first changes the answer from four to two here.
- Inspect `by_branch` with
  [`@code_typed`](https://docs.julialang.org/en/v1/stdlib/InteractiveUtils/#InteractiveUtils.@code_typed).
  Look for a numeric comparison for `Float64` and a constant `false`
  for `missing`. Measure both predicates in the same `findfirst` call.
  Test any custom `ismissing` methods too. Only `missing` matches `::Missing`.
- Vary the position of the first match and the fraction of missing
  values. These trials start with existing vectors. Include any
  conversion required by the caller and check that it preserves
  the values and types of the nonmissing entries.

## Preserve a type stored as a callable

A field parameter can record a function such as `abs2`. What if the
caller passes `Float64` as the conversion function? Both `Float32`
and `Float64` have type `DataType`. Use a
[`Type{T}` field](https://docs.julialang.org/en/v1/manual/types/#man-typet-type)
to preserve the selected target in the enclosing type.

```julia
using BenchmarkTools, InteractiveUtils

struct Transform{F,A}
    apply::F
    data::A
end

run_transform(t::Transform) = map(t.apply, t.data)
typed_transform(f::Type{T}, x::A) where {T,A} = Transform{Type{T},A}(f, x)

x = Float32[-2, 3]
@assert run_transform(Transform(abs2, x)) == Float32[4, 9]
ordinary = Transform(Float64, x)
precise = typed_transform(Float64, x)
@assert fieldtype(typeof(ordinary), :apply) === DataType
@assert fieldtype(typeof(precise), :apply) === Type{Float64}
left, right = run_transform(ordinary), run_transform(precise)
@assert typeof(left) === typeof(right) === Vector{Float64}
@assert left == right == [-2.0, 3.0]

consume(t) = sum(run_transform(t))
plain_call(types, x) = consume(Transform(only(types), x))
typed_call(types, x) = consume(typed_transform(only(types), x))

types = DataType[Float64]
@assert consume(ordinary) === consume(precise) === 1.0
@assert plain_call(types, x) === typed_call(types, x) === 1.0
@code_warntype run_transform(ordinary)
@code_warntype run_transform(precise)
@code_warntype consume(precise)
@code_warntype typed_call(types, x)

display(@benchmark consume($ordinary))
display(@benchmark consume($precise))
display(@benchmark plain_call($types, $x))
display(@benchmark typed_call($types, $x))
```

- Compare the inferred element type of the two `run_transform` results.
  Both calls produce the same `Vector{Float64}` here. With `ordinary`,
  the compiler can lose track of the element type.
- The first pair of trials reuses existing objects. Use this comparison
  when the caller already holds the transform and sums its output.
- The second pair includes looking up the target type and constructing
  the object. `@code_warntype` can show `Any` for `typed_call(types, x)`
  and `Float64` for `consume(precise)`. Measure the whole operation
  with the caller's input sizes and range of target types.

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

## Keep mixed arguments when specializing on length

If a caller splats a collection into a method such as `positives`,
compare a [length parameter](https://docs.julialang.org/en/v1/manual/methods/#Parametrically-constrained-Varargs-methods)
with the original method. Preserve the range of accepted calls.

```julia
using BenchmarkTools, InteractiveUtils, Test

positives(xs::Real...) = count(>(0), xs)
by_length(xs::Vararg{Real,N}) where {N} = count(>(0), xs)
same_type(xs::Vararg{T,N}) where {T<:Real,N} = count(>(0), xs)

mixed = (1, -2.0, 3)
@test_throws MethodError same_type(mixed...)
for args in ((), (1,), (1, -2), (1, -2, 3), mixed, (1, -2.0, 3, 4))
    @test positives(args...) === by_length(args...) === count(>(0), args)
end
display(collect(Base.specializations(@which positives(mixed...))))
display(collect(Base.specializations(@which by_length(mixed...))))

values = Real[mixed...]
@test count(>(0), values) == positives(values...) == by_length(values...)
display(@benchmark positives($mixed...))
display(@benchmark by_length($mixed...))
display(@benchmark positives($values...))
display(@benchmark by_length($values...))
display(@benchmark count(>(0), $values))
```

- `Real` allows each argument to have its own real type. Binding a
  shared `T` in `same_type` rejects the mixed call. To accept arbitrary
  types as in `f(xs...)`, try `xs::Vararg{Any,N}` with `where {N}`.
- Look for `Vararg` in the first set of method instances. The second
  can include a separate instance for each length and combination of
  types. Time the first batch of lengths the caller actually uses in
  a fresh process per variant. Instance counts alone cannot predict
  compilation time.
- Compare the two tuple calls first. The tuple type already describes
  the number and types of its elements. The next two calls splat a
  `Vector{Real}` whose length and concrete element types can vary at
  runtime. The final trial counts directly on the vector. Repeat with
  the caller's actual container, especially for long or varying inputs.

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

## Keep the accumulator type stable

This function sums squared magnitudes above a cutoff. Existing callers
expect the integer `0` when no sample qualifies and a `Float32` otherwise.
Preserve that distinction while
[stabilizing the loop variable](https://docs.julialang.org/en/v1/manual/performance-tips/#Avoid-changing-the-type-of-a-variable).
Use vectors of `Float32` or `ComplexF32` here.

```julia
using BenchmarkTools, InteractiveUtils, Random

function above_threshold(x, cutoff)
    total = 0
    for v in x
        e = abs2(v)
        if e > cutoff
            total += e
        end
    end
    return total
end

function tracked_total(x, cutoff)
    total = zero(real(eltype(x)))
    found = false
    for v in x
        e = abs2(v)
        if e > cutoff
            total += e
            found = true
        end
    end
    return found ? total : 0
end

rng = Xoshiro(42)
for T in (Float32, ComplexF32)
    x = randn(rng, T, 4096)
    for input in (T[], T[0], T[1], x)
        for c in (-1f0, 0.5f0, Inf32)
            @assert tracked_total(input, c) === above_threshold(input, c)
        end
    end
    @assert tracked_total(T[0], 0.5f0) === 0
    @assert tracked_total(T[0], -1f0) === 0f0
    cutoff = 0.5f0
    @code_warntype above_threshold(x, cutoff)
    @code_warntype tracked_total(x, cutoff)
    display(@benchmark above_threshold($x, $cutoff))
    display(@benchmark tracked_total($x, $cutoff))
end
```

- Both functions can show a small union in the `Body` line of
  `@code_warntype`. Inspect `total` inside the loop. In `above_threshold`
  it changes from `Int` to `Float32` on the first match. In `tracked_total`
  it stays a `Float32`.
- [`real(eltype(x))`](https://docs.julialang.org/en/v1/base/math/#Base.real)
  gives the type of the squared magnitude for these inputs. Initializing
  with `zero(eltype(x))` would produce a complex total for complex inputs.
  Starting with `0.0` can change rounding. For `Float32[4096, 1]` with
  a cutoff of `0.5f0`, the sum rounds to `16777216f0` in single precision
  and reaches `16777217.0` in double precision.
- Track `found` separately. With a negative cutoff, a zero sample qualifies.
  Checking `iszero(total)` would return the wrong type for that case.
- Repeat the benchmark with a cutoff that accepts all or none of the
  samples. Try the caller's input order and sizes. Keep the extra state
  only if timing improves enough to justify it.
