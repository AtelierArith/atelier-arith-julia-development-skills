# Check the cost of a Julia closure

Choose one example. Save it as `closures.jl` in a
[project with BenchmarkTools](../SKILL.md#reuse-a-benchmark-project)
and run `julia --startup-file=no --project=. closures.jl`.
Inspect the closure's body on real arguments and verify the behavior
of each captured binding before changing it.

## Preserve updates to a captured variable

When a [captured variable](https://docs.julialang.org/en/v1/manual/performance-tips/#man-performance-captured)
appears as `Core.Box`, inspect the types reaching the operation that uses it.
A `let cutoff = cutoff` block creates a new binding. Use it only if the
closure should ignore later reassignments in the outer scope.

Here the predicate must see each update. Both versions accept only
`Float64` cutoffs. Compare the same scan with and without a type declaration
on the shared variable.

```julia
using BenchmarkTools, InteractiveUtils, Random

function make_filter(start::Float64)
    cutoff = start
    above(x) = x > cutoff
    update!(value::Float64) = (cutoff = value)
    return above, update!
end

function make_typed_filter(start::Float64)
    cutoff::Float64 = start
    above(x) = x > cutoff
    update!(value::Float64) = (cutoff = value)
    return above, update!
end

values_to_check = rand(Xoshiro(42), 4096)
for create in (make_filter, make_typed_filter)
    above, update! = create(0.25)
    @assert above(0.5)
    update!(0.75)
    @assert !above(0.5)
    @assert count(above, values_to_check) == count(>(0.75), values_to_check)
    @show create fieldtypes(typeof(above))
    @code_warntype above(0.5)
    display(@benchmark count($above, $values_to_check))
end
```

Both predicates can still use a box. Follow the read of `cutoff` through
any type assertion to the comparison. Look for an inferred `Bool` return
and compare allocations in `count`. The benchmark excludes construction
and updates. Include them if they matter to the caller. A typed local
converts values on assignment, so check which types the original setter accepts.

### Distinguish a new binding from a copy

A [`let` block](https://docs.julialang.org/en/v1/manual/variables-and-scoping/#Let-Blocks)
can keep a reference to the same mutable object. Here the closure ignores
a later reassignment but sees an edit to the original vector.

```julia
let original = [1]
    data = original
    read_first = let data = data
        () -> first(data)
    end
    data = [2]
    @assert read_first() == 1
    original[1] = 3
    @assert read_first() == 3
end
```

If the result must stay fixed, capture the required value or copy the
relevant data when constructing the closure. Include that cost when
creation is frequent.

## Avoid boxing a recursive local function

For a recursive closure, inspect the call through its own name. Here a
local function splits an interval in half and combines its two results.
The example assumes a dense `Float64` vector and valid integer bounds.
Keep the same grouping of additions in both implementations.

On Julia 1.13+, [`@__FUNCTION__`](https://docs.julialang.org/en/v1/base/base/#Base.@__FUNCTION__)
refers to the function containing the macro. It can avoid capturing a
mutable binding for the recursive call. Keep it inside the recursive
function. Inside another closure, including one created by `@spawn`,
it refers to that inner closure.

```julia
using BenchmarkTools, InteractiveUtils, Random

function make_range_sum(values)
    function visit(lo, hi)
        lo > hi && return zero(eltype(values))
        lo == hi && return values[lo]
        mid = lo + (hi - lo) ÷ 2
        return visit(lo, mid) + visit(mid + 1, hi)
    end
    return visit
end

function make_self_sum(values)
    function visit(lo, hi)
        lo > hi && return zero(eltype(values))
        lo == hi && return values[lo]
        mid = lo + (hi - lo) ÷ 2
        return (@__FUNCTION__)(lo, mid) + (@__FUNCTION__)(mid + 1, hi)
    end
    return visit
end

signal = rand(Xoshiro(42), 1024)
original = make_range_sum(signal)
revised = make_self_sum(signal)
for (lo, hi) in ((1, 0), (1, 1), (5, 29), (1, length(signal)))
    @assert isequal(original(lo, hi), revised(lo, hi))
end
for visit in (original, revised)
    @show fieldtypes(typeof(visit))
    @code_warntype visit(1, 1024)
    display(@benchmark $visit(1, 1024))
end
```

Check the return type of `visit(1, 1024)` and the allocations during
traversal. If the package supports Julia versions before 1.13, a named
helper such as `visit(values, lo, hi)` can pass the vector explicitly
on each recursive call. A closure can still expose the original
two-argument API.
