# An Integrant system under `jolt watch`

The full pattern, taken from jolt-lang/examples `watch-example` (a web server
whose visit count and socket survive each restart).

## deps.edn

```clojure
{:paths ["src"]
 :deps {jolt-lang/ring-chez-adapter
        {:git/url "https://github.com/jolt-lang/ring-chez-adapter"
         :git/tag "v0.12.0" :git/sha "8c9219aa86f6187365c8d3b8461727bd8dd21a86"}
        weavejester/integrant {:git/url "https://github.com/weavejester/integrant"
                               :git/sha "bcad6bcf35b62d3a32a453dc26b6d3a4d659dc01"}
        weavejester/dependency {:mvn/version "0.2.1"}
        meta-merge/meta-merge {:mvn/version "1.0.0"}}
 :tasks {dev "jolt watch -m app.system"
         serve {:doc "run the server" :main-opts ["-m" "app.system"]}}}
```

## The system namespace

```clojure
(ns app.system
  (:require [app.counter]
            [app.handler]
            [app.server]
            [integrant.core :as ig]))

(def config
  {:app/counter {:start 0}
   :app/handler {:counter (ig/ref :app/counter)}
   :app/server  {:port 3000 :handler (ig/ref :app/handler)}})

;; defonce: kept when this namespace reloads, so the hook finds the old system
(defonce system (atom nil))

;; A failed start leaves what it did build in the exception's data. Halt that,
;; and whatever of the old system it never resumed, so nothing keeps a port.
(defn- build [f old]
  (try
    (f)
    (catch clojure.lang.ExceptionInfo e
      (let [built (:system (ex-data e))]
        (some-> built ig/halt!)
        (doseq [[k v] old :when (not (contains? built k))]
          (ig/halt-key! k v)))
      (throw e))))

(defn start! []
  (let [old @system]
    (reset! system nil)
    (reset! system (if old
                     (do (ig/suspend! old)
                         (build #(ig/resume config old) old))
                     (build #(ig/init config) nil)))))

(defn stop! []
  (some-> @system ig/halt!)
  (reset! system nil))

;; jolt watch calls this after reloading the namespace; it requires every
;; component, so any change reloads it last
(defn after-ns-reload []
  (start!))

(defn -main [& _]
  (start!)
  (loop [] (Thread/sleep 3600000) (recur)))
```

`ig/suspend!` then `ig/resume` defaults to halt plus init for each key
(`suspend-key!` defaults to `halt-key!`, `resume-key` to `init-key`), so a
component with no resume methods is simply rebuilt from the new code.

Reset `system` to nil before resuming: if the resume throws, the next save
takes the `ig/init` branch instead of resuming a halted system.

## A component that keeps state

```clojure
(ns app.counter
  (:require [integrant.core :as ig]))

(defmethod ig/init-key :app/counter [_ {:keys [start]}]
  (atom start))

;; same config: hand back the old atom; changed config: start over
(defmethod ig/resume-key :app/counter [k opts old-opts counter]
  (if (= opts old-opts)
    counter
    (ig/init-key k opts)))
```

Compare `opts` with `old-opts`. Returning the old value unconditionally means
config edits to that component are silently ignored, and an `init-key` that
validates its config never runs.

## A server that keeps its socket

```clojure
(ns app.server
  (:require [integrant.core :as ig]
            [ring-chez.adapter :as adapter]))

(defmethod ig/init-key :app/server [_ {:keys [handler port]}]
  (adapter/run-server handler {:port port}))

(defmethod ig/halt-key! :app/server [_ server]
  (adapter/stop-server server))

;; suspend leaves it listening
(defmethod ig/suspend-key! :app/server [_ _server])

;; same port: point the running server at the new handler; else replace it
(defmethod ig/resume-key :app/server [k opts old-opts server]
  (if (= (:port opts) (:port old-opts))
    (adapter/swap-handler! server (:handler opts))
    (do (ig/halt-key! k server)
        (ig/init-key k opts))))
```

`run-server` returns immediately; the process is kept alive by `-main`'s
sleep loop (and by `jolt watch` itself after `-main` returns).

## The handler

```clojure
(ns app.handler
  (:require [app.counter :as counter]
            [integrant.core :as ig]))

(defn handle [counter _request]
  {:status 200
   :headers {"Content-Type" "text/plain"}
   :body (str "Hello, visitor #" (counter/visit! counter) "\n")})

(defmethod ig/init-key :app/handler [_ {:keys [counter]}]
  (fn [request] (handle counter request)))
```

No resume method, so each restart builds a new closure over the new code.

## What was verified

Under `jolt watch -m app.system` on jolt 0.8.34: editing the handler swaps it
into the running server without closing the socket and keeps the count;
changing the port moves the server; changing the counter's `:start` restarts
the count; a component that throws in `init-key` takes the system down with
the error reported and frees the port; a file that doesn't read leaves the old
system running.
