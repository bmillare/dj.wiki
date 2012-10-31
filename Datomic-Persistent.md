If you want to connect with to remote database with ssh, be sure to forward 3 ports (e.g.
4334, 4335, and 4336).

```lisp
(require '[datomic.api :as d])

(def uri "datomic:free://localhost:4334/test")
(d/create-database uri)
(def conn (d/connect uri))
```

# Basics

## Transactions

http://docs.datomic.com/transactions.html

## Defining attributes

In datomic, a schema must be specified for all existing attributes. A schema is merely a set of datums for each attribute. We must have preexisting attributes to do this.

## Required attributes about attributes
:db/ident
name of attribute as a keyword :<namespace.namespace...>/<name>

:db/valueType
can be:
:db.type/[keyword, string, boolean, long, bigint, float, double, bigdec, ref, instant, uuid, uri, bytes]

:db/cardinality
:db.cardinality/[one many]

## Optional

:db/doc
:db/unique -> :db.unique/[value identity nil]
:db/index
:db/fulltext
:db/isComponent
:db/noHistory

## Installing an attribute
1. create attribute entity
2. associate attribute entity with the built-in database partition entity :db.part/db

## Partitions

TODO