- mysql as default inline db engine 

## Beeline
[Hive CLI 和 Beeline的区别](https://blog.csdn.net/u013230189/article/details/108159520)
- Hive CLI based on Apache Thrift server
  - connect to `HiveServer1`
- Beeline based on JDBC
  - connect to `HiveServer2`

## alternative runtime
- Presto -> Trino
- Spark
- Drill
- Impala


[In fact, the genesis of Trino, formerly known as Presto, came about due to these slow Hive query conditions at Facebook back in 2012.](https://trino.io/blog/2020/10/20/intro-to-hive-connector.html)

Trino reuses all of these components (storage, metastore, data organization specification) in Hive architecture except for the runtime.

![image](https://user-images.githubusercontent.com/7227589/204124866-5acc62c0-406d-4c6e-9111-183386e06bca.png)


# tags
- hadoop ecosystem

# Reference
- [hive-driver Docs: Getting started](https://github.com/lenchv/hive-driver/blob/master/docs/readme.md)
