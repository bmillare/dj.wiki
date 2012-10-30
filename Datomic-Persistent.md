If you want to connect with to remote database with ssh, be sure to forward 3 ports (e.g.
4334, 4335, and 4336).

```lisp
(require '[datomic.api :as d])

(def uri "datomic:free://localhost:4334/test")
(d/create-database uri)
(def conn (d/connect uri))
```