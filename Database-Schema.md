A keyspace definition that is enough for the prototyping
```sql
CREATE KEYSPACE IF NOT EXISTS my_app_test
    WITH replication = {'class': 'SimpleStrategy', 'replication_factor' : 1};
```

Main table to store `items` with all their payload
```sql
CREATE TABLE IF NOT EXISTS my_app_test.items (
    id timeuuid,
    itemId bigint,
    creationDate timestamp,
    payload text,
    PRIMARY KEY (id, itemId, creationDate)
) WITH CLUSTERING ORDER BY (itemId DESC, creationDate DESC);
```

Index table to retrieve `items` by `itemId`
```sql
CREATE TABLE IF NOT EXISTS my_app_test.items_by_item_id (
    itemId bigint,
    id timeuuid,
    creationDate timestamp,
    PRIMARY KEY (itemId, id, creationDate)
) WITH CLUSTERING ORDER BY (id DESC, creationDate DESC);
```