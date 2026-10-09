# NeoQL

> **Specification:** [`spec/neoql.md`](spec/neoql.md) (Draft v0.1). Reference implementation: [neodb](https://github.com/neospacetech/neodb).

**NeoQL** is the canonical query and data manipulation language for NeoDB, designed for graph, table, and key-value datasets. It provides a concise, expressive syntax for defining datasets, inserting, querying, and managing data. NeoQL can be used directly via CLI or through SDKs in multiple programming languages.

Table of Contents

[Overview](#overview)

[Key Features](#key-features)

[Grammar & Syntax](#grammar--syntax)

[NeoQL CLI](#neoql-cli)

[SDK Usage (Coming Soon)](#sdk-usage-coming-soon)

[Transactions](#transactions)

[Examples](#examples)

[Versioning & Changelog](#versioning--changelog)

## Overview

NeoQL is a text-based canonical language designed for NeoDB.

It allows developers to:
- Define datasets of various types (graph, table, kvs).
- Insert, update, and delete objects.
- Query datasets with filters, aggregation, and graph traversal.
- Manage transactions and batch operations.

NeoQL can be consumed via:
- NeoQL CLI — for testing or power users.
- SDKs — Python, Rust, or other languages can generate NeoQL commands.
- Direct engine input — NeoQL commands can be sent directly to NeoDB for execution.

## Key Features:
- Dataset Types: graph, table, kvs
- CRUD Operations: Create, Read, Update, Delete
- Graph Traversal: Navigate graph datasets with traverse
- Aggregation Functions: count, sum, avg, min, max
- Filters: Conditional selection using AND (and extensible)
- Transactions: begin transaction, end transaction, commit, rollback
- Nested Inserts: Insert objects into fields of other objects

## Grammar & Syntax

NeoQL is formally defined using Lark grammar. [See the canonical spec](spec/neoql.md).

## NeoQL CLI

The NeoQL CLI provides a REPL for interactive commands:

```bash
neodb> create dataset users(graph{id(int, pk), name(str(255)), age(int)})
neodb> add {id=1, name="Alice", age=25} into users
neodb> users({age>20})
neodb> begin transaction
neodb> add {id=3, name="Charlie"} into users
neodb> commit
```

Commands are translated into NeoQL internally and executed by NeoDB.

Supports nested inserts, filters, and basic graph operations.

## SDK Usage (Coming Soon)

NeoQL can be generated via SDKs:

Python example:
```python
from neodb import NeoDB

db = NeoDB(...)

class User:
    __neo_schema__ = {
        "id": "int, pk",
        "name": "str(255)",
        "age": "int"
    }

    def __init__(self, id, name, age):
        self.id = id
        self.name = name
        self.age = age

db.create_dataset(User, dataset_type="graph")

# Insert objects
db.insert("users", User(1, "Alice", 25))

# Query objects
results = db.select("users").filter(age__gt=20).execute()

for user in results:
    print(user.name)
    ##  Charlie

with db.transaction() as tx:
    tx.insert("users", [User(2, "Charlie", 30), User(3, "David", 22)])
    tx.delete("users").filter(id=1)
    error = 0 / 0
    # Transactions Abort on Exception and suppress the exception

for user in db.select("users").execute():
    print(user.name)
    ## Charlie
```

## Transactions

NeoQL supports multi-command transactions:

```
begin transaction
add {id=4, name="David"} into users
add {id=5, name="Eve"} into users
commit
```

begin transaction → start staging commands

end transaction → stage completed commands

commit [id] → execute staged transaction

rollback [id] → discard staged transaction

## Examples

### Nested Inserts:
```
add {id=1, name="Alice", age=25, friends={id=2, name="Bob", age=30}} into users
```

### Graph Traversal:
```
users({id=1}).traverse(friends({age>15}), depth=2)
```

### Aggregation:
```
users({age>20}).aggregate(score, avg)
```

## Versioning & Changelog

- 1.0.0 – MVP: CRUD, filters, graph traversal, transactions, nested inserts

- Future versions may add:
  - OR/NOT in filters
  - Advanced graph operations
  - Binary protocol support
  - More dataset types