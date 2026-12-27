# Read BenchmarkTools results

Save the example as `trials.jl` in a project with BenchmarkTools and run
`julia --startup-file=no --project=. trials.jl`. Use the same package
version and measurement settings for the comparison.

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
call. Check each relevant path directly when allocations are prohibited.
