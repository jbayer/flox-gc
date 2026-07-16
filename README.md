# flox-gc

A Flox environment that runs [`flox gc`](https://flox.dev) for you — at most once a day, in the background, without ever slowing down your shell.

`flox gc` cleans up data left behind by deleted environments and garbage-collects the Nix store, but there's no built-in scheduler for it, so it's easy to forget until the store has grown large. This environment fills that gap: on activation it kicks off `flox gc` (at most once every 24 hours), detached and logging to a file, and returns immediately. The first shell each day starts the cleanup; every other shell that day is a near-instant no-op.

## Usage

Add one line to your shell startup file (`~/.zshrc`, `~/.bashrc`, or equivalent) so the daily cleanup runs automatically every time you open a shell:

```sh
# Daily flox gc (launches gc in the background, then exits — does not stay activated)
flox activate -r jbayer/flox-gc -- true
```

The `-- true` runs the activation hook (which launches the background gc) and exits without leaving the environment activated, so your shell is untouched. The first new shell each day launches the real `flox gc`; every other shell that day is a near-instant no-op thanks to the daily throttle. The garbage collection runs detached, so your shell never waits on it — even when the Nix store GC takes a while.

### Run from a local directory instead of FloxHub

If you keep a local checkout of this environment, point at it with `-d <dir>` instead of `-r <owner>/flox-gc`:

```sh
# Daily flox gc from a local checkout
flox activate -d /path/to/flox-gc -- true
```

This runs the exact code on disk — nothing is fetched from FloxHub — which is the safest option, since you control every change. Use the same line in your `~/.zshrc` / `~/.bashrc`.

Check on the most recent run any time:

```sh
cat "$HOME/workspaces/gc/flox-gc/.flox/cache/gc.log"   # local checkout
```

When run from FloxHub (`-r jbayer/flox-gc`), the cache lives under Flox's managed cache directory for that environment; the log path is printed each time a run is launched.

> ⚠️ **Run your own copy, not mine.** `flox activate -r jbayer/flox-gc` pulls *this* environment from FloxHub and runs its activation hook on your machine every time — fetching whatever the latest version happens to be. That means any change I push here later runs on your machine automatically. You should not let someone else's code run on your machine on trust like that. Copy it to your own FloxHub account first, review the hook, and run your copy:
>
> ```sh
> flox pull --copy jbayer/flox-gc -d flox-gc   # detached copy you own
> ${EDITOR:-less} flox-gc/.flox/env/manifest.toml   # read the on-activate hook
> flox push -d flox-gc                          # publishes to YOUR account
> ```
>
> Then use your own reference everywhere:
>
> ```sh
> flox activate -r <your-floxhub-user>/flox-gc -- true
> ```
>
> Now nothing changes underneath you unless you pull and push it yourself.

## Why this exists

`flox gc` is maintenance you're supposed to run periodically, but nothing reminds you to. Left alone, deleted-environment data and unreferenced store paths accumulate and eat disk. This environment turns "remember to run `flox gc`" into "it already ran this morning," without adding a cron entry or a background daemon — it piggybacks on the shells you open anyway.

## How it works

On activation, the `on-activate` hook:

1. **Throttles** — runs at most once per day. The timestamp is written up front, so a slow or failing GC costs one launch per day rather than a relaunch on every shell. Any shell within 24 hours of the last launch returns immediately.
2. **Launches in the background** — spawns `flox gc` detached with `nohup`, so shell startup is never blocked by the Nix-store GC. The log is printed on launch.
3. **Logs the result** — a small wrapper writes a start line, the `flox gc` output, and a final `exit <code>` line to `gc.log` in the environment's cache directory (overwritten each run, so the file always shows the latest run's status).

It's built to stay out of your way:

- **Never blocks your shell.** The GC runs detached; the activating shell returns as soon as the job is launched, even if `-- true` exits immediately afterward (`nohup` keeps the job alive).
- **Runs at most once a day.** The daily throttle means opening ten shells triggers one cleanup, not ten.
- **No prompt, no `sudo`.** `flox gc` only removes garbage and data for already-deleted environments, so it runs automatically and unprivileged.

## Requirements

- Flox already installed (the hook calls `flox gc`)
- Works on `aarch64-darwin`, `x86_64-darwin`, `aarch64-linux`, and `x86_64-linux`

## What it installs

Nothing. The hook relies only on `flox` itself (present in the activation context) and POSIX `date`/`mkdir`, so there are no pinned packages to pull in.
