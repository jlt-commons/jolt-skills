---
name: jolt-watch
description: "Watch-driven development on Jolt (Clojure on Chez Scheme): run a program under `jolt watch` so every saved edit reloads the changed namespace and its dependents into the running process, with no REPL connected. Use when the user wants a server, game, job or other long-running jolt program to pick up edits on save; mentions `jolt watch`, reloading on save, hot reload, live reload, the reloaded workflow, `after-ns-reload`, `defonce` state surviving a reload, or restarting an Integrant system on each change; or when an agent needs to iterate on a running jolt program without an nREPL session."
---

# Watch-driven development

`jolt watch` runs a program and keeps it running. Each time a source file is
saved, jolt reloads that namespace and every namespace that depends on it, in
dependency order. A reload that fails is reported on stderr and the program
keeps running the code it had; saving a fix loads it.

Read the `jolt` skill first (project layout, deps, tasks). For evaluating
single forms against a live process, use the `jolt-nrepl` skill instead; the
two combine (`jolt watch` with no arguments is a REPL that also reloads).

```bash
jolt watch -m my.app              # run my.app's -main, reload on save
jolt watch -m my.app arg1 arg2    # with arguments
jolt watch scripts/job.clj        # run a script once, reload what it requires
jolt watch                        # a plain REPL that reloads on save
jolt watch --interval 200 -m my.app   # poll every 200 ms (default 500)
```

- Only the project's own source dirs are watched, not dependencies in the
  cache.
- A script run by path runs once. The project namespaces it requires are
  reloaded, the script itself is not. To run a changed script again, use
  `jolt run`.
- When `-main` returns, the process stays up and keeps reloading into whatever
  it started (a server, a window) until ^C.

## What a reload does

Namespaces are reloaded **on top of themselves** through `jolt.reload` with
every namespace treated as `:no-unload`:

| Thing | After a reload |
|---|---|
| A var | Same var, new value; running code calls the new definition next time |
| `def` | Evaluated again |
| `defonce` | Keeps its value |
| `^:jolt.reload/keep` def | Keeps its value (jolt after 0.8.34; on 0.8.34 use `defonce`) |
| A def deleted from the file | Still defined until the process restarts |
| `after-ns-reload` fn in the ns | Called right after the ns loads |
| `before-ns-unload` fn | Never called: nothing is unloaded |

Data the old code built is untouched: an atom keeps its contents, a thread
keeps running the fn it was given, a server keeps the handler value it was
started with. So the program must be built to be torn down and started again.

## Designing a program for watch

1. **No state in code.** Functions take their resources (db, server, atoms)
   as arguments. No global atom or connection in a `def`.
2. **Every resource has a stop.** Whatever opens a socket, starts a thread or
   connects to a db has a matching function that releases it.
3. **One marked place for state that outlives a reload.** Usually a single
   `(defonce system (atom nil))` in the namespace that assembles the program.
4. **Restart from a hook.** That namespace requires every component namespace,
   so any change reloads it too, last. Its `after-ns-reload` stops the old
   system and starts a new one on the new code.

Pass handlers as vars or look them up through the system so a restart is
enough; never capture a fn value somewhere a restart doesn't replace.

## Integrant (recommended)

Integrant runs on jolt (`weavejester/integrant` from git, plus
`weavejester/dependency` and `meta-merge` from Maven). Declare the system as
data, give each component `init-key` / `halt-key!`, and restart with
suspend/resume, as integrant-repl's `reset` does:

```clojure
(ns app.system
  (:require [app.handler] [app.server] [integrant.core :as ig]))

(def config
  {:app/handler {}
   :app/server  {:port 3000 :handler (ig/ref :app/handler)}})

(defonce system (atom nil))

(defn start! []
  (let [old @system]
    (reset! system nil)
    (reset! system (if old
                     (do (ig/suspend! old) (build #(ig/resume config old) old))
                     (build #(ig/init config) nil)))))

(defn after-ns-reload [] (start!))

(defn -main [& _]
  (start!)
  (loop [] (Thread/sleep 3600000) (recur)))
```

`build` halts a half-built system when a component throws; see
[references/integrant.md](references/integrant.md) for it, for components
that carry state across a restart (`resume-key`, `suspend-key!`), and for a
server that keeps its socket and swaps in the new handler. The runnable
version is jolt-lang/examples `watch-example`.

Without Integrant the shape is the same: a `defonce` holding what is
running, a `start!` that stops the old instance and builds a new one, and
`after-ns-reload` calling `start!`.

## Working under watch as an agent

Run the program in the background with its output captured, then edit and
read the log:

```bash
jolt watch -m app.system > watch.log 2>&1 &
# edit a file, wait past the poll interval (~1 s), then:
tail watch.log
```

What the log tells you:

- `jolt watch: reloaded app.handler app.system`: the edit loaded, in that
  order.
- `jolt watch: Failed to read ./src/app/handler.clj` plus the reader error:
  the file doesn't parse; the old code is still running.
- `jolt watch: Failed to load namespace: app.system` plus a cause: a
  namespace threw while loading, or `after-ns-reload` threw (for Integrant,
  a component's `init-key`). Fix and save; the reload retries.
- No line after an edit: the file isn't under a watched source dir, the
  edit landed within the same second as the last scan, or it's the script
  itself.

Check behaviour by exercising the program (curl the server, read its
output file), not by restarting it. Stop with `kill` on the background job.
A reported failure is shown once until its text changes, so an unchanged
error after a second save is not a new error.

## Pitfalls

- **Top-level side effects run on every reload.** A `(start-server!)` at the
  top of a namespace starts another server each save. Put it in `-main` or a
  hook.
- **A loop at the top level of `-main` keeps running old closures** it built
  before the reload; call through vars (`(step)`) so it picks up new code.
- **Removed defs linger** until restart; a test that passes under watch may
  fail on a cold start. Restart now and then.
- **`defrecord`/`deftype` redefinitions** make new classes; instances from
  the old system don't satisfy protocols extended to the new one. Restarting
  the system rebuilds them.
