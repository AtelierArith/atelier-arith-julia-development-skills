# Check Julia timings and allocations

Choose one example. Save it as `trials.jl` in a
[project with BenchmarkTools](../SKILL.md#reuse-a-benchmark-project)
and run `julia --startup-file=no --project=. trials.jl`. Keep Julia and
package versions and measurement settings fixed for each comparison.

| Observation | What to check |
| --- | --- |
| A trial reports zero bytes despite occasional copies | [Separate branches and a full cycle](#find-allocations-that-a-trial-can-hide) |
| A call looks too fast or includes a large copy | [Constant folding and setup costs](#check-what-the-call-includes) |
| A cached slice seems cheap to allocate | [Memory reachable from the result](#check-what-a-small-result-keeps-alive) |
| Each call mutates its input | [Setup and evaluations per sample](#reset-mutable-inputs-between-samples) |
| A small speedup disappears on the next run | [Paired trials in alternating order](#compare-the-variation-between-runs) |

## Find allocations that a trial can hide

A trial with a zero allocation estimate can include calls that allocate.
Here a caller wants an independent snapshot on every other call. Compare
each case separately and time a complete cycle.

```julia
using BenchmarkTools
@show VERSION pkgversion(BenchmarkTools)

function snapshot!(slot, x, save)
    if save
        slot[] = copy(x)
    end
    return nothing
end

function cycle!(slot, x)
    snapshot!(slot, x, false)
    snapshot!(slot, x, true)
end

flip!(flag) = (flag[] = !flag[])

x = collect(1:4096)
slot = Ref(Int[])
previous = slot[]
snapshot!(slot, x, false)
@assert slot[] === previous
cycle!(slot, x)
@assert slot[] == x && slot[] !== x

flag = Ref(false)
mixed = @benchmark snapshot!($slot, $x, save) setup=(save = flip!($flag)) evals=1
skipped = @benchmark snapshot!($slot, $x, false) evals=1
saved = @benchmark snapshot!($slot, $x, true) evals=1
pair = @benchmark cycle!($slot, $x) evals=1

function report(t)
    return (; samples=length(t), evals=params(t).evals,
            median_ns=time(median(t)), bytes=memory(t), allocations=allocs(t))
end

@show report(mixed) report(skipped) report(saved) report(pair)
```

- The [setup expression](https://juliaci.github.io/BenchmarkTools.jl/stable/manual/#Setup-and-teardown-phases)
  changes the flag once per sample, outside the timed call. With `evals=1`
  each sample evaluates its timed expression once. The function never
  reads the previous snapshot.
- Use `time(median(t))` for the median time in nanoseconds. In
  BenchmarkTools 1.8.0, `time(t)` returns the minimum. When a trial
  mixes slow and fast calls, inspect the distribution with `display(t)`.
- Each [trial](https://github.com/JuliaCI/BenchmarkTools.jl/blob/v1.8.0/src/trials.jl)
  keeps separate minima for bytes and allocation counts. These stay the
  same in `median(t)`. With multiple evaluations, each sample's
  [allocation estimates](https://github.com/JuliaCI/BenchmarkTools.jl/blob/v1.8.0/src/execution.jl)
  are divided by the evaluation count and rounded down first.
- Compare `mixed` with `skipped` and `saved`. The mixed trial can
  report zero allocations. `pair` includes a copy on every sample and
  reports the cost of **two calls together**. Use the caller's actual
  sequence when estimating the total cost of a batch.

Use [[profiling-julia-performance]] to trace the allocation in a warmed
call. When allocations are prohibited, also check the signature with
AllocCheck. Both values of `save` have type `Bool`, so static analysis
can flag a possible copy even when one measured call skips it.

## Check what the call includes

A reduction may look allocation-heavy if the measurement includes
preparing its input. A scalar benchmark can also look surprisingly
fast if the compiler knows the answer in advance. Use a dense
`Float64` vector here so the copy has independent storage.

```julia
using BenchmarkTools

squared_error(x) = abs2(x - 0.25)
loss(x) = sum(squared_error, x)

function check_loss(x)
    expected = sum(squared_error.(x))
    actual = @time loss(x)
    @assert actual ≈ expected
    kernel = @allocated loss(x)
    with_copy = @allocated loss(copy(x))
    discarded = @allocated copy(x)
    saved = @timed copy(x)
    @assert saved.value == x && saved.value !== x
    return (; kernel, with_copy, discarded, retained=saved.bytes)
end

xs = collect(range(0.0, 1.0; length=4096))
check_loss(xs)
@show check_loss(xs)

x = 0.75
input = Ref(x)
@assert squared_error(input[]) == 0.25
display(@benchmark squared_error(0.75))
display(@benchmark squared_error($x))
display(@benchmark squared_error($input[]))
display(@benchmark loss($xs))
```

- Read the second [`@time`](https://docs.julialang.org/en/v1/base/base/#Base.@time)
  result after the warmup. The function runs the reduction several
  times. Restore the starting state between calls for mutating code.
- [`@allocated`](https://docs.julialang.org/en/v1/base/base/#Base.@allocated)
  reports bytes allocated on the heap. It includes work in the arguments.
  Here `with_copy` includes copying a dense vector. Use `kernel` when
  the caller already has that vector.
- `@allocated` discards the result. Compare `discarded` with `retained`,
  where [`@timed`](https://docs.julialang.org/en/v1/base/base/#Base.@timed)
  returns the copy and its allocation statistics. On Julia 1.11.9 the
  compiler can eliminate the unused copy, leaving `discarded` at zero.
  On Julia 1.13.5 both measurements can include the copy. Verify the
  result and measure how the caller uses it.
- Compare the literal, the interpolated value and the load from `input`.
  The compiler can [fold a constant expression](https://juliaci.github.io/BenchmarkTools.jl/stable/manual/#Understanding-compiler-optimizations).
  With `$input[]` the timed expression reads a mutable `Ref` and includes
  that load. Use this as a diagnostic. The timings can be similar.
- Use the full reduction over varying inputs to judge a change to
  `squared_error`. The compiler can optimize the loop as a whole.
  Multiplying a scalar timing by the vector length can misstate the cost.

## Check what a small result keeps alive

A cache stores 16 values from each large input. Check the bytes
allocated during the call and the objects reachable from its result.

```julia
keep_view(x) = view(x, 1:16)
keep_copy(x) = x[1:16]

function measure_slice(f, data)
    f(data)
    trial = @timed f(data)
    return (; allocated=trial.bytes, reachable=Base.summarysize(trial.value))
end

data = zeros(262_144)
window = keep_view(data)
snapshot = keep_copy(data)
@assert window == snapshot
@show measure_slice(keep_view, data) measure_slice(keep_copy, data)
@show Base.summarysize(data) Base.summarysize((data, window))

data[1] = 1.0
@assert window[1] == 1.0 && snapshot[1] == 0.0
```

- `allocated` gives the bytes allocated on the heap during a warmed
  call. The view can allocate zero bytes and still keep a 2 MiB input alive.
- [`Base.summarysize`](https://docs.julialang.org/en/v1/base/base/#Base.summarysize)
  estimates bytes reachable from the result. If the caller also keeps
  `data`, measure `(data, window)` together to count the parent once.
  Adding the two separate sizes would count it twice. These measurements
  do not give peak memory or process size.
- If only the slice must survive, a copy can let Julia reclaim the
  parent. Check whether later writes should be visible. A shallow copy
  of a vector of mutable objects still shares those objects.

## Reset mutable inputs between samples

To time an in-place sort on random rows, restore the original order
before each call. Here each row is an independent dense vector.
Copying the outer vector alone leaves the rows shared.

```julia
using BenchmarkTools, Random

function sort_rows!(rows)
    for row in rows
        sort!(row)
    end
    return rows
end

rng = Xoshiro(42)
input = [rand(rng, 128) for _ in 1:32]
original = copy.(input)
@assert first(copy(input)) === first(input)
@assert sort_rows!(copy.(input)) == sort.(input)

display(@benchmark sort_rows!(rows) setup=(rows = copy.($input)) evals=1)
display(@benchmark sort_rows!(copy.($input)) evals=1)
@assert input == original
```

- The first trial copies each row during [setup](https://juliaci.github.io/BenchmarkTools.jl/stable/manual/#Setup-and-teardown-phases).
  Setup runs once per sample. With `evals=1`, each call gets new rows.
  More evaluations would time later sorts on already sorted data.
  The in-place sort itself can still allocate temporary storage.
- The second trial includes the copies. Use that boundary if the caller
  needs to keep the original rows. Compare time and allocations.
- A [shallow copy](https://docs.julialang.org/en/v1/base/base/#Base.copy)
  like `copy(input)` would let the first sort change the source for
  later samples. Check the original after benchmarking.
- If two rows should refer to the same vector, `copy.(input)` would
  break that relationship. Recreate the required sharing in setup.

## Compare the variation between runs

If the caller only needs a count, compare creating a temporary mask
with counting directly. Use `Float64` inputs here. Decide how to handle
missing values before applying the change more widely. For
`[1, missing]` and a cutoff of zero, `mask_count` returns `missing`
and `direct_count` throws a `TypeError`.

```julia
using BenchmarkTools, Random, Statistics

mask_count(xs, c) = sum(xs .> c)
direct_count(xs, c) = count(>(c), xs)

function measure_count(f, xs, c)
    trial = @benchmark $f($xs, $c) evals=1 samples=200 seconds=0.5
    return (; ns=time(median(trial)), bytes=memory(trial),
            allocations=allocs(trial), samples=length(trial))
end

xs = rand(Xoshiro(42), 65_536)
cutoff = 0.25
for x in (xs, Float64[], [cutoff, NaN, Inf, -Inf])
    @assert direct_count(x, cutoff) === mask_count(x, cutoff)
end

ratios = map(1:6) do k
    first, second = isodd(k) ? (mask_count, direct_count) : (direct_count, mask_count)
    a = measure_count(first, xs, cutoff)
    b = measure_count(second, xs, cutoff)
    before, after = isodd(k) ? (a, b) : (b, a)
    @show k before after
    after.ns / before.ns
end
@show median(ratios) extrema(ratios)
```

- The assertions warm both methods on the same data. Alternate the
  measurement order to check whether the second method tends to win
  regardless of which one runs first.
- Compare the median times **within each pair**. A ratio below one
  means the candidate took less time. A ratio of 0.8 means a 20%
  reduction in time. Report allocated bytes and counts separately.
- Look at all six ratios. Their range describes variation between
  runs. To see variation within a trial, add `display(trial)` before
  the return in `measure_count` during a separate diagnostic run.
- To check the noise level, give `direct_count` the same body as
  `mask_count` and repeat in a fresh process. If the original difference
  is comparable to that variation, report the timing as inconclusive.
- Repeat with representative inputs, then recheck the surrounding
  workload. A caller that reuses the mask would lose useful work
  if the change removed it.
