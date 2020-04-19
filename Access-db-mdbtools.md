## Goals
* To access Access DB

## Examples
Already included in Kali
* mdb-array, mdb-header, mdb-parsecsv, mdb-schema, mdb-tables, mdb-export, mdb-hexdump, mdb-prop, mdb-sql, mdb-ver
* List tables: `mdb-tables -1 backup.mdb` and `mdb-tables -1 backup.mdb | grep auth`
* Use the db for query: `mdb-sql -p backup.mdb`

After mdb-sql, use sql to query:
* `1 => select * from auth_user`
* `2 => go`

