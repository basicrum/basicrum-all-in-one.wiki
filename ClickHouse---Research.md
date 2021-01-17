1. Low cardinality column instead of an extra dimension tables
2. clickhouse-local - for running queries on CSV files
3. Performance (Codecs and Compression): https://youtu.be/fGG9dApIhDU?t=1735 Delat, DoubleDelta combined with Compression algorithm LZ4, ZSTD
4. Cache bypass ```SET min_bytes_to_use_direct_io=1``` in clickhouse-client before executing a query.

 ...