# 一、setup

+ iOS will use build-in plain db if no has been set
+ Android must set a db

**Demo**

```
/***** iOS *****/
// set encrypted db
private let _db = try! HPDB(encryptionKey: "123456789")
HPDBContext.default.db = _db

/***** Android *****/
HPDBContext.db = HPDBAdapter(MainApplication.context!!, encryptionKey = "123456789")
```

# 二、API(iOS、Android almost the same!!!)

+ 参数此处不做描述, IDE中会自动补全
+ 每个API都有多种变种, 会根据传入的参数不同自行判定
+ 对于某些比较危险的或者不常用的操作不提供shortcut API,例如删除表、查询表的schema,但仍可自行调用db执行sql
    + iOS: HPDBSQL
    + Android: HPDBSQLBuilder

API           |DESC
--------------|------------------
db_findAll    |查找符合条件的记录
db_findFirst  |查找符合条件的第一条记录
db_createTable|创建表
db_insert     |插入一条或多条记录
db_update     |更新某条记录
db_delete     |删除符合条件的记录

**async示例 :**

***iOS :***
```
// async
boType.db_insert(records: s_data ) {_,_ in}
// sync
boType.db_insert(records: s_data )
```

***Android :***
```
// async
boType.db_insert(rs) {}
// sync
boType.db_insert(rs)
```