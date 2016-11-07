# Schema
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

# Queries
Inserting new `item`:
```sql
INSERT INTO my_app_test.items (id, itemId, creationDate, payload) VALUES(eb796bc2-a4c3-11e6-800a-8b086679b245, 12345, 1478507205756, 'Chop Suey');
INSERT INTO my_app_test.items_by_item_id (id, itemId, creationDate) VALUES(eb796bc2-a4c3-11e6-800a-8b086679b245, 12345, 1478507205756);

```

Deleting `item`:
```sql
DELETE FROM my_app_test.items_by_item_id WHERE itemId = 12345 AND id = eb728df0-a4c3-11e6-800a-8b086679b245;
DELETE FROM my_app_test.items WHERE id = eb728df0-a4c3-11e6-800a-8b086679b245;
```

Retrieve `items` by `itemId`:
* first of all retrieve `id` from `items_by_item_id` table
* retrieve `item` from `items` table by this `id`

```sql
SELECT * FROM my_app_test.items_by_item_id WHERE itemId = 7;
SELECT * FROM my_app_test.items WHERE id = ce3940b1-a4c5-11e6-9981-295bd97fb40f;
```