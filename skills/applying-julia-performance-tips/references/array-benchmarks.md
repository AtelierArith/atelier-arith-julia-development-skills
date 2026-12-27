# Compare Julia array optimizations

Choose one experiment that matches the measured cost. The fixed-size
and threaded examples have their own commands. For the others, save
the Julia code as `arrays.jl` in a [project with BenchmarkTools](../SKILL.md#reuse-a-benchmark-project) and run
`julia --startup-file=no --project=. arrays.jl`.

Use representative shapes and element types for the real comparison. Check
values, axes, mutation and storage sharing before interpreting timings.
Compare median time, allocated bytes and allocation counts.

| Observation | What to check |
| --- | --- |
| Broadcasting builds temporaries or repeats an expensive call | [Fusion and caching](#measure-both-directions-of-broadcast-fusion) |
| A loop allocates after reading a configuration | [Function barriers and output reuse](#separate-dynamic-setup-from-buffer-reuse) |
| A slice is scanned repeatedly | [A view and a single copy](#compare-a-view-with-a-copy) |
| Several writes target the same index | [Repeated indices and `@views`](#check-repeated-indices-before-using-views) |
| Transposing a matrix changes performance | [Strides and loop order](#match-loop-order-to-storage) |
| Each item has a small fixed shape | [Views, `SVector` and scalar arithmetic](#try-a-fixed-size-inner-operation) |
| An index comes from another array | [Checks before or inside the loop](#validate-indices-read-from-another-array) |
| Threads write to different bits of a mask | [Independent writes before packing](#avoid-concurrent-writes-to-a-packed-mask) |

## Measure both directions of broadcast fusion

```julia
using BenchmarkTools, Random

function split_error(x, center)
    residual = x .- center
    return abs2.(residual)
end
fused_error(x, center) = abs2.(x .- center)

rng = Xoshiro(42)
x = rand(rng, 512, 128)
center = 0.25
let saved = copy(x), expected = split_error(x, center)
    a = fused_error(x, center)
    @assert isequal(a, expected) && isequal(x, saved)
    b = fused_error(x, center)
    fill!(a, -1.0)
    @assert isequal(b, expected) && isequal(x, saved)
end
display(@benchmark split_error($x, $center))
display(@benchmark fused_error($x, $center))

weighted(x, logw) = x .* exp.(logw)
function cached_weights(x, logw)
    w = exp.(logw)
    return x .* w
end

logw = rand(rng, size(x, 1))
@assert isequal(weighted(x, logw), cached_weights(x, logw))
display(@benchmark weighted($x, $logw))
display(@benchmark cached_weights($x, $logw))

weights = [1.0, 3.0]
total = sum(weights)
shares = similar(weights)
@. shares = weights / total
@assert shares == weights ./ sum(weights) == [0.25, 0.75]
```

`fused_error` removes a temporary. Each call still needs to return an
independent matrix. Two calls that [reshape the same scratch vector](https://docs.julialang.org/en/v1/base/arrays/#Base.reshape)
can pass a value check. On these disposable inputs, squared errors are
nonnegative. Fill `a` with `-1.0` and check that `b` and `x` stay unchanged.

In the second pair, fusion can repeat `exp` for every column. Inspect
`Base.Broadcast.combine_axes(x, logw)` to see which axes it spans.
Caching trades a vector allocation for fewer calls. Repeat with a single
column to see how reuse affects the decision.

Before using [`@.`](https://docs.julialang.org/en/v1/base/arrays/#Base.Broadcast.@__dot__),
identify calls that should run once. In the last example,
`@. shares = weights / sum(weights)` would use `sum.(weights)` and
write `[1.0, 1.0]`. Inspect the expansion with
`@macroexpand @. shares = weights / sum(weights)`.
Compute the total first or use `shares .= weights ./ sum(weights)`.
Both update the existing buffer. Check that its element type can hold
the result. For a [random shift](https://docs.julialang.org/en/v1/manual/functions/#man-vectorized),
`x .+ randn()` shares one draw while `x .+ randn.()` draws once per element.

## Separate dynamic setup from buffer reuse

Use a dictionary to simulate a configuration boundary where the compiler
cannot infer the stored types. This example uses dense `Float64` arrays
and a `Float64` center.

```julia
using BenchmarkTools, InteractiveUtils, Random, Test

function errors_from_config(config)
    x, center = config[:x], config[:center]
    out = similar(x)
    for i in eachindex(out, x)
        out[i] = abs2(x[i] - center)
    end
    return out
end

function squared_errors!(out, x, center)
    axes(out) == axes(x) || throw(DimensionMismatch("expected matching axes"))
    for i in eachindex(out, x)
        out[i] = abs2(x[i] - center)
    end
    return out
end
squared_errors(x, center) = squared_errors!(similar(x), x, center)
errors_via_kernel(config) = squared_errors(config[:x], config[:center])

x = rand(Xoshiro(42), 512, 128)
center = 0.25
config = Dict{Symbol,Any}(:x => x, :center => center)
out = similar(x)
expected = abs2.(x .- center)
@assert isequal(errors_from_config(config), expected)
@assert isequal(errors_via_kernel(config), expected)
@assert squared_errors!(out, x, center) === out
@assert isequal(out, expected)

wrong_shape = fill(NaN, reverse(size(x)))
@test length(wrong_shape) == length(x)
@test_throws DimensionMismatch squared_errors!(wrong_shape, x, center)
@test all(isnan, wrong_shape)

@code_warntype errors_from_config(config)
@code_warntype squared_errors!(out, x, center)
display(@benchmark errors_from_config($config))
display(@benchmark errors_via_kernel($config))
display(@benchmark squared_errors($x, $center))
display(@benchmark squared_errors!($out, $x, $center))
```

Compare `errors_from_config` with `errors_via_kernel`. Both read the same
configuration and allocate a result. Inspect the inferred element type and
arithmetic in the loop. The call at the boundary can still use dynamic
dispatch while the kernel specializes on its arguments. If the configuration
has a fixed schema, also consider storing the fields in a concrete type.

Compare `squared_errors` with `squared_errors!` to isolate result allocation.
The caller must supply a correctly typed, writable buffer disjoint from the
input. Every element is overwritten, so this benchmark can reuse `out`
without resetting its contents. Keep the allocating method for callers
that retain earlier results.

Check matching axes before writing when each output must have the
same coordinates as its input. In
[Julia 1.13.5](https://github.com/JuliaLang/julia/blob/v1.13.5/base/abstractarray.jl#L394-L404),
`eachindex(wrong_shape, x)` gives the same linear indices for both
matrices. Every access can pass a bounds check even though the dimensions
are reversed. Test that a rejected call leaves the output untouched.

Matching axes do not guarantee independent storage. For example, these two
views overlap. A forward loop that writes directly from `src` to `dest`
would read the previous iteration's result. If callers expect the values
at entry, take a snapshot first.

```julia
a = [2.0, 3.0, 4.0, 5.0]
src = view(a, 1:3)
dest = view(a, 2:4)
@assert axes(dest) == axes(src)
squared_errors!(dest, copy(src), 0.0)
@assert a == [2.0, 4.0, 9.0, 16.0]
```

Include the copy in the benchmark when the caller needs it. If multiple
destination indices refer to the same element, even a snapshot of the
source cannot give those indices independent results.

## Compare a view with a copy

For repeated reads of scattered elements, test whether
[copying once](https://docs.julialang.org/en/v1/manual/performance-tips/#Copying-data-is-not-always-bad)
improves locality enough to pay for the allocation. Scan the same selection
once per threshold.

```julia
using BenchmarkTools, Random

counts(data, cuts) = map(c -> count(>(c), data), cuts)
rng = Xoshiro(42)
data = rand(rng, 262_144)
idx = randperm(rng, length(data))[1:65_536]
for cuts in ([0.5], collect(0.05:0.05:0.95))
    @assert counts(view(data, idx), cuts) == counts(data[idx], cuts)
    display(@benchmark counts(view($data, $idx), $cuts))
    display(@benchmark counts($data[$idx], $cuts))
end
```

Compare the median time and memory for one scan and for 19 scans.
`$data[$idx]` times the copy. Interpolating the whole slice as
`$(data[idx])` would copy it before timing starts. Repeat with the caller's
index pattern. For a cached result, [measure what stays reachable](trials.md#check-what-a-small-result-keeps-alive)
and check whether the caller needs an independent snapshot.

## Check repeated indices before using views

For a dense vector of counters, decide whether an update applies once
per distinct index or once per occurrence. Keep `ids` separate from `x`.
Here `x[ids] .+= 1` works like `x[ids] .= x[ids] .+ 1`. The
[slice on the right](https://docs.julialang.org/en/v1/base/arrays/#Base.@view)
copies the selected values. [`@views`](https://docs.julialang.org/en/v1/base/arrays/#Base.@views)
lets that read share storage with the destination.

```julia
using BenchmarkTools, Random

function sliced!(x, ids)
    x[ids] .+= 1
    return x
end

function viewed!(x, ids)
    @views x[ids] .+= 1
    return x
end

function increment!(x, ids)
    checkbounds(x, ids)
    for i in ids
        x[i] += 1
    end
    return x
end

ids = [1, 1, 3]
@show sliced!(zeros(Int, 3), ids) viewed!(zeros(Int, 3), ids)
@assert increment!(zeros(Int, 3), ids) == [2, 0, 1]
@assert increment!(zeros(Int, 3), unique(ids)) == [1, 0, 1]

indices = randperm(Xoshiro(42), 4096)
initial = zeros(Int, length(indices))
for f in (sliced!, viewed!, increment!)
    @assert all(==(1), f(copy(initial), indices))
    @show f
    display(@benchmark $f(x, $indices) setup=(x = copy($initial)) evals=1)
end
```

- On Julia 1.13.5, `sliced!` produced `[1, 0, 1]` and `viewed!`
  produced `[2, 0, 1]`. A read through the view could see the earlier
  write. Avoid relying on the order of writes in a broadcast.
- Use a serial loop to count every occurrence. For one increment per
  distinct index, use [`unique(ids)`](https://docs.julialang.org/en/v1/base/collections/#Base.unique)
  and include its cost if the caller must compute it.
  [`checkbounds`](https://docs.julialang.org/en/v1/base/arrays/#Base.checkbounds)
  checks all indices before the first write. A loop that checks one index
  at a time can leave a partial update on error.
- The benchmark uses a permutation so all three operations agree.
  Each sample starts with a fresh copy outside the timed section.
  Repeat with the caller's index pattern after checking the result.

## Match loop order to storage

Compare two loop orders and the generic `eachindex` traversal. Use a
count so the order of floating-point additions cannot change the answer.
In a comma-separated loop the last index varies fastest.

```julia
using BenchmarkTools, LinearAlgebra, Random

function by_column(A)
    n = 0
    for j in axes(A, 2), i in axes(A, 1)
        n += A[i, j] > 0
    end
    return n
end

function by_row(A)
    n = 0
    for i in axes(A, 1), j in axes(A, 2)
        n += A[i, j] > 0
    end
    return n
end

function by_index(A)
    n = 0
    for i in eachindex(A)
        n += A[i] > 0
    end
    return n
end

X = randn(Xoshiro(42), 1024, 1024)
for A in (X, transpose(X), view(X, 1:2:size(X, 1), :))
    @show size(A) strides(A) typeof(eachindex(A))
    expected = count(>(0), A)
    for f in (by_column, by_row, by_index)
        @assert f(A) == expected
        @show f
        display(@benchmark $f($A))
    end
end
```

For these arrays, [`strides`](https://docs.julialang.org/en/v1/base/arrays/#Base.strides)
gives the distance in elements for a step along each axis. The dense
matrix has unit stride along its first axis. A lazy transpose exchanges
the strides without moving data. The view skips every other row.

If a caller needs transposed data, compare changing the loop order with
materializing `permutedims(X)`. Time the copy once plus the same number
of scans as the lazy transpose. Try both a single pass and repeated
passes with different thresholds.

Start with [`eachindex`](https://docs.julialang.org/en/v1/base/arrays/#Base.eachindex)
for generic code. It chooses an indexing style and does not guarantee
unit-stride access. Some arrays have no fixed strides. Check the actual
shapes and layouts of all inputs and outputs before specializing a loop.
Reordering must preserve the result and any dependencies between iterations.

## Try a fixed-size inner operation

Consider [StaticArrays.jl](https://juliaarrays.github.io/StaticArrays.jl/stable/api/)
when the shape of a small operation is known before execution. A batch
of 3D cross products has a fixed point dimension and a variable number
of points. Keep the batch in ordinary matrices and try an `SVector{3}`
for each point.

This optional example also needs StaticArrays. To try it outside a package,
save it as `crosses.jl` and run it in a temporary environment.

```sh
julia --startup-file=no -e '
    using Pkg
    Pkg.activate(; temp=true)
    Pkg.add(["BenchmarkTools", "StaticArrays"])
    include("crosses.jl")
'
```

Use dense, three-row `Float64` matrices and a disjoint output. Compare
`cross` on column views, `cross` on static vectors and a loop that writes
the components directly. All three measurements include reading the
inputs and writing the result. The second includes the conversions.

```julia
using BenchmarkTools, Random
using LinearAlgebra: cross
using StaticArrays: SVector

function check_shapes(out, a, b)
    axes(out) == axes(a) == axes(b) && size(a, 1) == 3 ||
        throw(DimensionMismatch("expected three matching 3 × n matrices"))
    return nothing
end

point3(v) = SVector{3}(v)
function crosses!(out, a, b, point)
    check_shapes(out, a, b)
    for j in axes(a, 2)
        u = point(view(a, :, j))
        v = point(view(b, :, j))
        out[:, j] .= cross(u, v)
    end
    return out
end

function scalar_crosses!(out, a, b)
    check_shapes(out, a, b)
    for j in axes(a, 2)
        a1, a2, a3 = a[1, j], a[2, j], a[3, j]
        b1, b2, b3 = b[1, j], b[2, j], b[3, j]
        out[1, j] = a2*b3 - a3*b2
        out[2, j] = a3*b1 - a1*b3
        out[3, j] = a1*b2 - a2*b1
    end
    return out
end

rng = Xoshiro(42)
a = rand(rng, 3, 4096)
b = rand(rng, 3, 4096)
out = similar(a)
baseline = crosses!(similar(a), a, b, identity)
@assert crosses!(out, a, b, point3) === out
@assert all(isapprox.(out, baseline; atol=8 * eps(Float64), rtol=0.0))
@assert scalar_crosses!(out, a, b) === out
@assert all(isapprox.(out, baseline; atol=8 * eps(Float64), rtol=0.0))

display(@benchmark crosses!($out, $a, $b, identity))
display(@benchmark crosses!($out, $a, $b, point3))
display(@benchmark scalar_crosses!($out, $a, $b))
```

The absolute tolerance here assumes unit-scale inputs. Recheck it for the
actual data. Compare a small batch with a large one. A view shares the
input column, but `cross` can still allocate its result. If both alternatives
avoid that cost, weigh the readability of the vector expression against
the import and first-call costs of a new dependency. Avoid creating a new
static type for every batch size.

## Validate indices read from another array

In `data[idx[j]]`, iterating over `eachindex(idx)` gives valid values
of `j`. The values stored in `idx` can still point outside `data`.
For dense `Float64` data and `Int` positions, compare checking each
read with validating the entire list first.

```julia
using BenchmarkTools, Random, Test

function checked_sum(data, idx)
    total = 0.0
    for i in idx
        total += data[i]
    end
    return total
end

function prechecked_sum(data::Vector{Float64}, idx::Vector{Int})
    checkbounds(data, idx)
    total = 0.0
    for i in idx
        total += @inbounds data[i]
    end
    return total
end

rng = Xoshiro(42)
data = rand(rng, 4096)
idx = rand(rng, eachindex(data), 8192)
@test checked_sum(data, idx) == prechecked_sum(data, idx)
@test prechecked_sum(data, Int[]) == 0.0
@test prechecked_sum([2.0, 3.0], [2, 1, 2]) == 8.0
@test_throws BoundsError prechecked_sum(data, [1, length(data) + 1])
display(@benchmark checked_sum($data, $idx))
display(@benchmark prechecked_sum($data, $idx))
```

- [`checkbounds(data, idx)`](https://docs.julialang.org/en/v1/base/arrays/#Base.checkbounds)
  checks every requested position for this `Vector{Int}` and throws
  on invalid input. Keep the data size and indices unchanged throughout
  validation and use. Compare the exceptions too. On Julia 1.13.5,
  the checked loop reports the first bad index. The precheck reports
  the entire index vector.
- A [Boolean mask](https://docs.julialang.org/en/v1/manual/arrays/#Logical-indexing)
  selects the positions of its true entries. Keep that case separate.
  Converting a mask to integers turns each false entry into index zero.
- Run the example with `julia --startup-file=no --check-bounds=yes --project=. arrays.jl`
  to exercise the annotated reads with checks enabled. Restore normal
  settings and compare the whole call, including validation. An extra
  pass over the index list can cost more than the checks it replaces.
- For generic arrays, `1:length(data)` can miss valid indices and include
  invalid ones. Test offset axes. If the API requires one-based indexing,
  enforce it with [`Base.require_one_based_indexing(data)`](https://docs.julialang.org/en/v1/base/arrays/#Base.require_one_based_indexing).
  This still leaves the index values to check.

## Avoid concurrent writes to a packed mask

A [`BitVector`](https://docs.julialang.org/en/v1/base/arrays/#Base.BitArray)
packs up to 64 values into eight bytes. Writes to different indices
can update the same 64-bit word. Keep writes to the mask serial.
The shared word can also invalidate the independence required by
`@simd ivdep`.

Compare a serial broadcast with a threaded loop that writes to a
`Vector{Bool}` and then packs the finished result. Use disjoint buffers
per call. Save this as `masks.jl` in a project with BenchmarkTools and
run `julia --startup-file=no --project=. --threads=4 masks.jl`. Repeat
with `--threads=1`.

```julia
using BenchmarkTools, Random, Test

function classify!(mask::BitVector, work::Vector{Bool}, data::Vector{Float64}, cutoff)
    axes(mask) == axes(work) == axes(data) ||
        throw(DimensionMismatch("expected matching axes"))
    Threads.@threads for i in eachindex(work, data)
        work[i] = data[i] > cutoff
    end
    return copyto!(mask, work)
end

broadcast_mask!(mask, data, cutoff) = (mask .= data .> cutoff)

@show Threads.nthreads()
data = rand(Xoshiro(42), 65_539)
cutoff = 0.25
expected = data .> cutoff
mask = falses(length(data))
work = Vector{Bool}(undef, length(data))
@test mask isa BitVector
@test expected isa BitVector
@test classify!(mask, work, data, cutoff) === mask
@test mask == work == expected
fill!(mask, false)
@test broadcast_mask!(mask, data, cutoff) == expected
display(@benchmark broadcast_mask!($mask, $data, $cutoff) evals=1)
display(@benchmark classify!($mask, $work, $data, $cutoff) evals=1)
@test mask == expected
```

- Both `falses(n)` and the comparison `data .> cutoff` produce packed
  vectors here. Check the destination type. `similar(mask)` also gives
  a packed vector. Allocate the scratch vector explicitly.
- Each [loop iteration](https://docs.julialang.org/en/v1/manual/multi-threading/#Using-@threads-without-data-races)
  writes one byte in `work`. `@threads` waits for the loop to finish
  before `copyto!` writes the packed mask.
- Both benchmarks reuse their buffers. Account for scratch space and
  time the entire operation, including scheduling and packing. For a
  cheap comparison, the serial broadcast can be faster. Repeat with
  the caller's predicate, sizes and thread count.
