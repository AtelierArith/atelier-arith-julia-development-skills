# Check numerical optimizations in Julia

Choose the section that matches the proposed change. Establish the
required accuracy and the caller's ownership of buffers or mutable
numbers before timing. For examples without a separate command,
save the block as `numbers.jl` in a [project with BenchmarkTools](../SKILL.md#reuse-a-benchmark-project).
Run `julia --startup-file=no --project=. numbers.jl`.

| Observation | What to check |
| --- | --- |
| An array comparison passes despite a bad element | [Norm and elementwise tolerances](#check-the-error-where-it-matters) |
| `map` allocates more for some inputs | [The type of zero in a branch](#check-the-element-type-after-mapping) |
| A shortcut changes rounding or overflows | [Quotients and squared magnitudes](#check-arithmetic-shortcuts-at-the-limits) |
| A temporary holds just three values | [Widening in `sum`](#remove-a-tiny-array-without-changing-the-sum) |
| A loop may reorder additions | [Reduction error with `@simd`](#check-a-reduction-before-enabling-simd) |
| A scalar result changes in a loop | [Reciprocals and `@fastmath`](#check-fast-math-at-different-loop-lengths) |
| Tiny floating-point values affect throughput | [Subnormal handling on one thread](#isolate-changes-to-subnormal-handling) |
| Large integers allocate inside a loop | [Private `BigInt` buffers](#reuse-a-private-bigint-accumulator) |

## Check the error where it matters

For approximate results, check whether the error bound applies to the
whole array or to each element. Array [`isapprox`](https://docs.julialang.org/en/v1/base/math/#Base.isapprox)
uses a norm by default. Here regrouping additions changes the second
value from `1.0` to `0.0` and still passes the array comparison.

```julia
using LinearAlgebra

x = [1e16, 1e16]
y = [0.0, -1e16]
z = [0.0, 1.0]
original = (x .+ y) .+ z
reordered = x .+ (y .+ z)
@assert original[2] == 1.0 && reordered[2] == 0.0
@assert axes(original) == axes(reordered)
@assert isapprox(original, reordered; rtol=1e-8, atol=0.0)
@assert !all(isapprox.(original, reordered; rtol=1e-8, atol=0.0))

reference = [0.0, 1.0]
candidate = [1e-13, 1.0 + 1e-9]
@assert axes(candidate) == axes(reference)
@assert isapprox.(candidate, reference) == [false, true]
@assert isapprox.(candidate, reference; atol=1e-12) == [true, false]
@assert all(isapprox.(candidate, reference; atol=1e-12, rtol=1e-8))

@assert !isapprox(1.0001, 1.0)
@assert isapprox(1.0001, 1.0f0)
```

Check axes before broadcasting a comparison because singleton dimensions
can expand. Choose tolerances from the caller's requirements.

- The default comparison rejects `1e-13` against zero. Setting `atol=1e-12`
  accepts the first pair. A positive `atol` sets the default `rtol` to
  zero, so the second pair now fails. Specify both when the caller
  allows absolute error near zero and relative error at larger scales.
- Check the result type too. With default tolerances for floating-point
  numbers, the less precise type can determine the relative tolerance.
  Changing one argument from `Float64` to `Float32` makes the last
  comparison pass with the same numerical values.

## Check the element type after mapping

Replace samples below a magnitude threshold with zero. The caller
needs a new `Float32` vector. Check the scalar function and the
array produced by `map` on inputs that exercise different branches.

```julia
using BenchmarkTools, InteractiveUtils

gate(x) = abs(x) < 0.25f0 ? 0 : x
typed_gate(x) = abs(x) < 0.25f0 ? zero(x) : x
gate_samples(xs) = map!(gate, similar(xs), xs)

@assert gate(0.125f0) === 0
@assert typed_gate(0.125f0) === 0f0
@code_warntype gate(0.125f0)
@code_warntype typed_gate(0.125f0)

for xs in (fill(0.5f0, 4096), repeat(Float32[0.5, 0.125], 2048))
    original = map(gate, xs)
    revised = map(typed_gate, xs)
    output = gate_samples(xs)
    @assert isequal(original, revised) && isequal(output, revised)
    @assert eltype(output) === eltype(revised) === Float32
    @show eltype(original) eltype(revised)
    display(@benchmark map(gate, $xs))
    display(@benchmark map(typed_gate, $xs))
    display(@benchmark gate_samples($xs))
end
```

- For `Float32` inputs, `gate` can return an `Int` or a `Float32`.
  Using [`zero(x)`](https://docs.julialang.org/en/v1/base/numbers/#Base.zero)
  keeps both branches in `Float32`. Check the type even when the
  values compare equal.
- On Julia 1.13.5, `map(gate, xs)` produced a `Vector{Float32}`
  for the constant input and a `Vector{Real}` for the mixed input.
  Compare allocations for each. Testing only the first input can
  hide the extra work.
- If callers depend on the scalar integer zero, keep `gate` and
  specify the destination with [`map!`](https://docs.julialang.org/en/v1/base/collections/#Base.map!).
  Both possible results fit in `Float32` here. The benchmark includes
  allocating the output with `similar`. Check conversions and the
  required element type before using this approach with other inputs.

## Check arithmetic shortcuts at the limits

Choose the rounding rule for an integer quotient before timing.
For signed integers, [`div`](https://docs.julialang.org/en/v1/base/math/#Base.div)
rounds toward zero, [`fld`](https://docs.julialang.org/en/v1/base/math/#Base.fld)
rounds down and [`cld`](https://docs.julialang.org/en/v1/base/math/#Base.cld)
rounds up. For example, use `cld(n, 2)` to count groups of two when
the last group may be incomplete. The final loop checks whether
squaring both sides preserves a magnitude comparison.

```julia
using Test

@test (div(-7, 3), fld(-7, 3), cld(-7, 3)) == (-2, -3, -2)
@test (div(7, 3), fld(7, 3), cld(7, 3)) == (2, 2, 3)
n = Int64(2)^53 + 1
@test cld(n, 2) == Int64(2)^52 + 1
@test ceil(Int64, n / 2) == cld(n, 2) - 1
@test_throws DivideError div(1, 0)
@test_throws DivideError div(typemin(Int), -1)

for limit in (1e-200, 1e200)
    z = complex(2 * limit, 0.0)
    @test abs(z) > limit
    @test abs2(z) == abs2(limit)
end
```

- For this `n`, `n / 2` has already rounded down to an integer-valued
  `Float64` by the time `ceil` runs. The count misses the last group.
  Check the result type and
  [division errors](https://docs.julialang.org/en/v1/manual/integers-and-floating-point-numbers/#Division-errors)
  when changing the calculation.
- Use [`abs2(z)`](https://docs.julialang.org/en/v1/base/math/#Base.abs2)
  when the caller needs the squared magnitude. Replacing
  `abs(z) > limit` with `abs2(z) > abs2(limit)` can change the
  comparison. Here both squares round to zero for the small limit
  and overflow to infinity for the large one. Check negative limits
  and values close to the threshold too.

## Remove a tiny array without changing the sum

In a hot loop, try removing a temporary such as `[a, b, c]`. Check
the result type before replacing [`sum`](https://docs.julialang.org/en/v1/base/collections/#Base.sum)
with scalar addition. For three `Int8` inputs, `sum` widens to `Int`.
Plain addition can overflow before the result is stored.

```julia
using BenchmarkTools, Random

array_total(a, b, c) = sum([a, b, c])
tuple_total(a, b, c) = sum((a, b, c))
wide_total(a::Int8, b::Int8, c::Int8) = Int(a) + b + c

v = Int8(100)
@assert array_total(v, v, v) === 300
@assert Int(v + v + v) === 44

rng = Xoshiro(42)
x, y, z = (rand(rng, Int8, 4096) for _ in 1:3)
expected = array_total.(x, y, z)
@assert eltype(expected) === Int
for f in (array_total, tuple_total, wide_total)
    result = f.(x, y, z)
    @assert eltype(result) === Int && result == expected
    @show f
    display(@benchmark $f.($x, $y, $z))
end
```

The scalar version widens the first operand before adding. Every sum of
three `Int8` values fits in `Int`. All three benchmarks include the result
vector. Compare time as well as allocations. The compiler can eliminate
the heap allocation for the small array and still do extra work.

Check mixed inputs separately. For `a = Int32(16_777_217)`,
`b = Int32(-16_777_216)` and `c = 0.0f0`, the array converts `a` to
`Float32`, losing one unit. On Julia 1.13.5, `array_total(a, b, c)`
returns `0.0f0` while `tuple_total(a, b, c)` adds the integers first
and returns `1.0f0`.

## Check a reduction before enabling SIMD

Julia can vectorize loops without annotations. Use
[`@simd`](https://docs.julialang.org/en/v1/base/base/#Base.SimdLoop.@simd)
only if reordering is valid. A floating-point reduction can then use a
different grouping of additions. Compare a well-conditioned input with
one that has substantial cancellation. Here the exact sum in both cases
is the number of ones.

```julia
using BenchmarkTools

function in_order(xs::Vector{Float64})
    total = 0.0
    for i in eachindex(xs)
        total += xs[i]
    end
    return total
end

function simd_sum(xs::Vector{Float64})
    total = 0.0
    @simd for i in eachindex(xs)
        total += xs[i]
    end
    return total
end

n = 65_536
for xs in (ones(n), [1e16; ones(n); -1e16])
    for f in (in_order, simd_sum, sum)
        result = f(xs)
        @show f result abs(result - n)
        display(@benchmark $f($xs))
    end
end
```

Record the error against the reference as well as the difference from
the original loop. The fastest acceptable method depends on the allowed
error and whether reproducibility is required. Equal outputs on one
processor do not establish that reordering is safe.

For loops that write arrays, check whether an iteration reads a value
written by another. The stronger `@simd ivdep` promises there are no
loop-carried memory dependencies. Overlapping views can invalidate it.

## Check fast math at different loop lengths

Even with finite inputs and an exact finite answer, an intermediate
value can overflow. Test the whole loop before using
[`@fastmath`](https://docs.julialang.org/en/v1/base/math/#Base.FastMath.@fastmath).
The annotated paths here illustrate failure cases.

Save this as `ratios.jl`. Run `julia --startup-file=no ratios.jl`
and repeat with `julia --startup-file=no --math-mode=ieee ratios.jl`.
The example needs a nonzero subnormal divisor. If the first assertion
fails, check the [subnormal setting](#isolate-changes-to-subnormal-handling).

```julia
function quotients!(out, xs, d, divide)
    for i in eachindex(out, xs)
        out[i] = divide(xs[i], d)
    end
    return out
end

fast_divide(x, d) = @fastmath x / d

@show VERSION get_zero_subnormals()
d = floatmin(Float64) / 8
@assert d > 0
@show inv(d)
for n in (1, 1024, 1025)
    xs = fill(d, n)
    expected = quotients!(similar(xs), xs, d, /)
    actual = quotients!(similar(xs), xs, d, fast_divide)
    @assert all(==(1.0), expected)
    @show n count(isfinite, actual) count(==(1.0), actual)
end

function checked_result(x, y)
    r = @fastmath x / y
    return isfinite(r) ? r : nothing
end

@show checked_result(floatmax(Float64), 0.5)
@show isfinite(Inf) (@fastmath isfinite(Inf))
```

- Each division should give one. The compiler can [replace division
  with multiplication by the reciprocal](https://llvm.org/docs/LangRef.html#fast-math-flags).
  Here `inv(d)` overflows. In one x86-64 run on Julia 1.13.5, a
  single division gave `1.0`, a batch of 1,024 had no finite results
  and a batch of 1,025 had one. The vectorized part of a loop and
  its last scalar iteration can use different instructions.
  Test short and long inputs, including a length with a remainder.
  Repeat inside the caller since inlining can change which operations
  the compiler selects.
- The intended result of `checked_result` on overflow is `nothing`.
  The call above returned `Inf` in the same run. Even with the check
  outside the macro, the compiler can assume the annotated division
  produces a finite result. Remove `@fastmath` from the division and
  verify that the call returns `nothing`.
- Compare with code that omits the macro. On Julia 1.13.5,
  `--math-mode=ieee` can change the division while leaving
  [macro rewrites](https://github.com/JuliaLang/julia/blob/v1.13.5/base/fastmath.jl)
  in place. The final expression still reports `true` for
  `@fastmath isfinite(Inf)`.

## Isolate changes to subnormal handling

Only test this if the application can tolerate losing very small values.
[`set_zero_subnormals(true)`](https://docs.julialang.org/en/v1/base/numbers/#Base.Rounding.set_zero_subnormals)
permits the processor to treat subnormal inputs or outputs as zeros. It
affects the current thread. Use a separate single-threaded process so
the task stays on that thread and other work is unaffected.

Save this example as `subnormals.jl` and run
`julia --startup-file=no --project=. --threads=1 subnormals.jl` in a
benchmark project with BenchmarkTools.

```julia
using BenchmarkTools

function halve!(out, xs)
    for i in eachindex(out, xs)
        out[i] = xs[i] * 0.5
    end
    return out
end

function probe(allow_zero, xs)
    previous = get_zero_subnormals()
    out = similar(xs)
    try
        set_zero_subnormals(allow_zero) || return nothing
        halve!(out, xs)
        trial = @benchmark halve!($out, $xs)
        return (; value=first(out), trial)
    finally
        set_zero_subnormals(previous)
    end
end

xs = fill(floatmin(Float64), 65_536)
strict = probe(false, xs)
relaxed = probe(true, xs)
@show bitstring(strict.value)
display(strict.trial)
if !isnothing(relaxed)
    @show bitstring(relaxed.value)
    display(relaxed.trial)
end
```

Half the smallest positive normal `Float64` is a nonzero subnormal.
Compare the stored bits after restoring the original setting. A platform
can decline the request or preserve the value. Repeat with representative
inputs and normal-sized values. Check downstream results before accepting
any speedup.

## Reuse a private BigInt accumulator

When profiling points to intermediate `BigInt` values, compare ordinary
arithmetic with [MutableArithmetics.jl](https://github.com/jump-dev/MutableArithmetics.jl).
Here each call must return an independent result and leave the inputs
unchanged, even when the starting value is one of the terms.

For this optional example, save the Julia block as `totals.jl` and use a
temporary project.

```sh
julia --startup-file=no -e '
    using Pkg
    Pkg.activate(; temp=true)
    Pkg.add(["BenchmarkTools", "MutableArithmetics"])
    include("totals.jl")
'
```

```julia
using BenchmarkTools
import MutableArithmetics as MA

function plain_total(start::BigInt, terms::Vector{BigInt})
    total = MA.mutable_copy(start)
    for x in terms
        total += x * x
    end
    return total
end

function reuse_total(start::BigInt, terms::Vector{BigInt})
    total = MA.mutable_copy(start)
    for x in terms
        MA.operate!(MA.add_mul, total, x, x)
    end
    return total
end

function buffered_total(start::BigInt, terms::Vector{BigInt})
    total = MA.mutable_copy(start)
    product = MA.buffer_for(MA.add_mul, BigInt, BigInt, BigInt)
    for x in terms
        MA.buffered_operate!(product, MA.add_mul, total, x, x)
    end
    return total
end

terms = [big(10)^30 + i for i in 1:1024]
start = first(terms)
before = MA.mutable_copy.(terms)
for xs in (BigInt[], terms)
    expected = plain_total(start, xs)
    for f in (reuse_total, buffered_total)
        result = f(start, xs)
        @assert result == expected && result !== start
        @assert terms == before
    end
end
display(@benchmark plain_total($start, $terms))
display(@benchmark reuse_total($start, $terms))
display(@benchmark buffered_total($start, $terms))
```

All paths copy the initial value inside the measurement. The second
updates only that private copy but can still allocate a temporary for
each product. The third reuses one product buffer per call. A shallow
copy of `terms` could share each mutable integer with the original,
hiding unexpected changes.
For a generic numeric API, `total = MA.operate!!(MA.add_mul, total, x, x)`
can also return a replacement when the operation cannot reuse `total`.
It still needs exclusive ownership of the accumulator.

Vary the operand sizes as well as the number of terms. Report the
allocations Julia observes. Count the cost of any copies the caller
needs to keep earlier results.
