# Measure Julia I/O at the caller

## Avoid building an intermediate string

When a caller needs [text on a stream](https://docs.julialang.org/en/v1/manual/performance-tips/#Avoid-string-interpolation-for-I/O),
try passing the parts directly to `println`. Compare the emitted text
before timing. Keep a string if the caller stores or returns one.

```julia
using BenchmarkTools

function interpolated(io, rows)
    for (id, state) in rows
        println(io, "row=$id state=$state")
    end
end

function parts(io, rows)
    for (id, state) in rows
        println(io, "row=", id, " state=", state)
    end
end

rows = [(i, isodd(i) ? "open" : "closed") for i in 1:1024]
@assert sprint(interpolated, rows) == sprint(parts, rows)
display(@benchmark interpolated(io, $rows) setup=(io = IOBuffer()) evals=1)
display(@benchmark parts(io, $rows) setup=(io = IOBuffer()) evals=1)
```

Save this as `printing.jl` in a [project with BenchmarkTools](../SKILL.md#reuse-a-benchmark-project).
Run `julia --startup-file=no --project=. printing.jl`.
Each sample writes one batch to a fresh buffer. The timing includes
buffer growth. Compare time and allocated
bytes, then repeat with the actual destination and flushing policy.
Direct printing exposes each value to the destination's `IOContext`.
A custom method that reads `:compact` can then produce different text.
Repeat the comparison with `sprint(parts, rows; context=:compact=>true)`
and the corresponding `interpolated` call if the caller uses this setting.
For numeric values, `write(io, x)` can change the output to binary.

## Defer formatting or skip an expensive computation

On Julia 1.8+, a [lazy string](https://docs.julialang.org/en/v1/base/strings/#Base.LazyString)
delays formatting until the string is accessed. It still evaluates
interpolated expressions when constructed. A captured object can change
before it is printed.

```julia
let values = [1]
    message = lazy"values=$values first=$(first(values))"
    values[1] = 2
    @assert String(message) == "values=[2] first=1"
end
```

If disabled logging should skip an expensive calculation, keep it inside
the [logging macro](https://docs.julialang.org/en/v1/stdlib/Logging/).
Given a vector `residuals`, `@debug "Residuals" energy=sum(abs2, residuals)`
computes its energy only if the message passes early filtering.
Keep required side effects outside the log expression.

## Overlap independent requests to workers

If a caller needs one result per worker, compare the entire batch. Keep
the same data placement, work per request and result order. In a project
with BenchmarkTools, save the example as `requests.jl` and start two
local workers. The example uses one Julia thread per process.

```sh
julia --startup-file=no --project=. --threads=1 -p 2 requests.jl
```

```julia
using BenchmarkTools, Distributed

function serial_requests(f, pids, chunks)
    return [remotecall_fetch(f, pids[i], chunks[i]) for i in eachindex(pids, chunks)]
end

function separate_fetches(f, pids, chunks)
    refs = [remotecall(f, pids[i], chunks[i]) for i in eachindex(pids, chunks)]
    return fetch.(refs)
end

function concurrent_requests(f, pids, chunks)
    out = Vector{Int}(undef, length(pids))
    @sync for i in eachindex(pids, chunks)
        Threads.@spawn begin
            out[i] = remotecall_fetch(f, pids[i], chunks[i])
        end
    end
    return out
end

nprocs() == 3 || error("Start Julia with -p 2")
pids = reverse(workers())  # Keep results in input order, even with reversed IDs.
chunks = [fill(i, 8192) for i in eachindex(pids)]
expected = sum.(chunks)
for batch in (serial_requests, separate_fetches, concurrent_requests)
    @assert batch(sum, pids, chunks) == expected
    display(@benchmark $batch(sum, $pids, $chunks) evals=1 samples=50)
end
```

- The first method waits for each reply before making the next request.
  The second submits all jobs first, then fetches the futures in order.
  The last overlaps calls to
  [`remotecall_fetch`](https://docs.julialang.org/en/v1/stdlib/Distributed/#Distributed.remotecall_fetch-Tuple%7BAny,%20Integer,%20Vararg%7BAny%7D%7D),
  combining the remote call and fetch in one request. Each local task
  writes to a separate slot indexed by input position. This example
  assumes every result is an `Int`.
- The assertions warm up each path. Compare median elapsed times. Include
  scheduling, transfers and waiting for replies. Allocation measurements
  in the caller exclude work on the remote processes. Change the payload
  size and repeat on the target system. Local workers share a machine.
  For short requests, scheduling can cost more than the overlap saves.
  If [moving data](https://docs.julialang.org/en/v1/manual/distributed-computing/#Data-Movement)
  dominates, try computing near the data and returning a smaller result.
- To check failure behavior in the REPL, insert `-i` before `requests.jl`
  in the command above. Run these two calls separately.
  In `serial_requests(maximum, pids, [Int[], [1]])`, the first worker
  receives an empty vector and the caller gets a `RemoteException`.
  Try `concurrent_requests(maximum, pids, [Int[], [1]])` next.
  [`@sync`](https://docs.julialang.org/en/v1/base/parallel/#Base.@sync)
  waits for all tasks and can throw a `CompositeException` containing
  task failures. Other jobs can finish even if one fails. Check side
  effects and the caller's error contract before changing the schedule.
