# Columnar databases

Column-oriented storage, compression techniques and their effect on analytical query performance.

## Storage and compression

- [Lightweight compression in DuckDB](https://duckdb.org/2022/10/28/lightweight-compression.html) - dictionary, RLE, bit-packing and frame-of-reference per column.
- [Storage model (QuestDB)](https://questdb.com/docs/concept/storage-model/) - partition by time, column files.
- [What is a columnar database? (QuestDB glossary)](https://questdb.com/glossary/columnar-database/)
- [Column storage for wide datasets (Andrew Wheeler)](https://andrewpwheeler.com/2022/09/29/column-storage-for-wide-datasets/)
- [Columnar compression support (QuestDB issue #1228)](https://github.com/questdb/questdb/issues/1228)

## Engine notes

- [Time-series database QuestDB 8.0 improves SQL performance and adds ZFS compression (InfoQ)](https://www.infoq.com/news/2024/07/questdb-database/)
- [DuckDB vs QuestDB (InfluxData)](https://www.influxdata.com/comparison/duckdb-vs-questdb/)
