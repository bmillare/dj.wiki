Unfortunately, due to ambiguity caused by the inability to specify what version to use for a particular package of software, Datomic must be specified as a dependency before you startup dj. Otherwise, datomic's dependency on the guava library conflicts with the guava library pulled in from cemerick.piggieback. The current work around is to add datomic as a dependency in the database profile.

## Starting up dj with datomic

`lein with-profile database repl`

I recommend creating a script for this as well.

Linux/Mac:

```sh
#!/bin/sh
cd ~/dj
lein with-profile database repl
```

Windows:
```sh
@echo off

cd C:\dj
C:\Users\foo\bin\lein.bat with-profile database repl

:EOF
```


## Basic Usage

```lisp
(require '[datomic.api :as d])
(def uri "datomic:mem://test")
(def conn (d/connect uri))
(def results (q '[:find ?e :where [?e :db/doc]] (d/db conn)))
```

## Recommend Reading

[Architecture Overview](http://docs.datomic.com/architecture.html) Read this first.

[Video that goes along with the overview](http://www.youtube.com/watch?v=RKcqYZZ9RDY)

[Watch this video for learning about querying](http://www.youtube.com/watch?v=bAilFQdaiHk)

[Query reference to study after watching the video](http://docs.datomic.com/query.html)

[In depth tutorial](http://docs.datomic.com/tutorial.html) This is the all-in-one reference to use. The code is unfortunately in Java and not clojure, but once you understand how to use the clojure api, you should be able to figure it out.

For a more separated listing, see [the reference section](http://docs.datomic.com/)

## Additional Resources

http://docs.datomic.com/clojure-api.html