# xl-cron

Cron expressions and a scheduler for [xlang](https://github.com/hasirciogluhq/xlang).

[![ci](https://github.com/hasirciogluhq/xl-cron/actions/workflows/ci.yml/badge.svg)](https://github.com/hasirciogluhq/xl-cron/actions/workflows/ci.yml)

## Install

```bash
xl pkg add github.com/hasirciogluhq/xl-cron
xl pkg install
```

## Usage

```xlang
from "std" import println
from "github.com/hasirciogluhq/xl-cron" import Scheduler

@entry fn main() -> i32 {
    local scheduler = Scheduler()
    local count = 0
    scheduler.add("* * * * * *", || {           // every second
        count++
        println("tick {}", count)
        if count == 2 { scheduler.stop() }
    })
    scheduler.run()                             // until stop
    return 0
}
```

### Expressions

```
┌ second, 0-59 (may be left out)
│ ┌ minute, 0-59
│ │ ┌ hour, 0-23
│ │ │ ┌ day of the month, 1-31, or L for the last one
│ │ │ │ ┌ month, 1-12 or JAN-DEC
│ │ │ │ │ ┌ weekday, 0-7 or SUN-SAT; 0 and 7 are Sunday
0 30 9 * * MON-FRI
```

A field is `*` (or `?`), a number, a range `1-5`, a step `*/15` or `8-18/2`, or a list of these with commas. As in crontab, a day and a
weekday that both have no `*` need only one of them to fit; when either contains `*`, as `*/2` does, both must fit.
`@hourly`, `@daily`, `@weekly`, `@monthly` and `@yearly` work too. `add` also takes `@every 5m` (a number and `s`, `m`, `h` or `d`),
which runs the job every period, the first one a period from now.

`parseCron` returns a `Result`; the error says what is wrong, such as ``hour: `24` is not between 0 and 23``.

```xlang
local workdays = parseCron("30 9 * * MON-FRI").unwrap()
local at = workdays.next(sysClockSeconds())     // Option<i64>, in Unix seconds
workdays.matches(at.unwrap())                   // true
```

### Scheduler

| Method | |
|---|---|
| `add(expression, f)` | runs a function or closure at these times; `Result<u64, String>` with an id |
| `addTimes(expression, n, f)` | the same, for `n` runs at most; `addTimes(expression, 1, f)` runs it once |
| `remove(id)` | takes the job out |
| `pause(id)`, `resume(id)` | holds a job back and lets it run again, from the next time after now; false when there is no such job |
| `nextRun(id)` | the next time of a job, `Option<i64>`; `None` when it is paused or done |
| `run()` | runs the jobs until `stop()` is called, from a job or another thread, or no job is left |
| `runPending()` | runs what is due and returns when the next job is, for a program with a loop of its own |

Jobs run one after another in the thread that calls `run`; `add`, `remove`, `pause`, `resume` and `stop` may be called from other
threads, and `add` wakes a `run` that waits. A job that takes longer than its interval, or whose time passed while the machine slept,
runs once and not once for every time it missed. A closure reads the variables around it in place, so they must live as long as the
scheduler. A job may remove itself, add jobs or call `runPending`; it is not run again while it runs.

### Time zones

Times are UTC unless you give a zone, a function that says how many seconds local time is ahead of UTC at a moment:

```xlang
fn istanbul(at: i64) -> i64 { return 3 * 3600 }

workdays.next(now, istanbul)
scheduler.zone = istanbul       // before adding jobs
```

When the clocks go forward, a time that is left out moves behind the change. When they go back, a time that comes twice counts once. An
expression for every hour, such as `*/5 * * * *`, goes on evenly through both.

## Development

```bash
xl test                          # unit tests
xl run examples/demo.xl          # the examples above
test/run.sh <xlc> <stdlib dir>   # what CI runs
```

CI runs the tests on Linux (x86-64, arm64) and Windows x86-64 with the newest `xlc` and stdlib releases.

Releases are made by [release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org/) on `main`. Merging its release pull request writes `CHANGELOG.md`, tags
the commit and creates the GitHub release.

## License

Apache 2.0
