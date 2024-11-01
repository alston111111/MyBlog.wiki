```
关系型数据库: e.g. MySQL -- 存储层 e.g. InnoDB 存储引擎
  e.g. MyISAM: MySQL与InnoDB引擎 融合之前的默认存储引擎 -- 不支持事务、堆表

MySQL SQL MyISAM

SQL层 --> 关系型 (关系代数)
table (SQL里面的概念，更加面向用户) -- relation (数学概念，更加理论化)

#### SE (Storage Engine) 特征:
  *** 数据存储
  * schematic (支持表结构): 表、列、索引、字段 的概念 (但是 非关系型)
    VS. rocksdb 纯K-V存储引擎(数据库) 没有表结构的概念;
  * 索引组织表 (row data as index record): 数据即索引、索引即数据;
    . row data & index record
    VS. 堆表 (row data as heap): MyISAM Engine / PG table / QcubicDB table???

////////////////////////////////
堆表 -- + index:
(1,2,a,b)
(1,2,a,c)
(1,3,a,z) -- del
... ... 
(100,3,x,y)
(50,2,z,b)
(80,5,j,h)


index record: <key, value>, value: address --> row data; (... ...)

VS.

索引组织表:
row data as index record;
row data: clustered index <PK-value, value>, value: non-pk-columns

PK as clustered index (B+-tree)
<1,(2,a,b)>, <50,(2,z,b)>, ...

SK as secondary index (B+-tree)
<sk=a,pk=1>, <z,50>, <x,100>
value: pk-value

any sk-index: <sk-fields-value, pk-value> ---> pk-value in clustered_index ==> row data.

row-id (6-Bytes) as clustered index key. (sys-column) ==> row data.
SQL table 没有主键;

////////////////////////////////

  * 数据结构: B+-tree
    . 数据的容器、自带索引结构 (Internal node(s) as the index for the records (keys) on leaf-node(s));
      用户数据记录、数据字典记录、其它辅助结构的数据记录 (ibuf records)
    . node <==> page.

  * 表空间: 一切的容器;
    * table --> table-space --> file(s) --> file system (OS)
      one file: page 16KB * #pages
    * table-space: sequence/array of page
    PS: 其实 fil_space 包含几大类: log, data, temporary, ? (undo???)
    我们这里所说的主要是指 space for data
      PS: ( (redo) LOG 是单独存储的了，是另外一回事，只不过在 fil_space 这一层抽象上 一起容纳进来，这也便于统一管理 space_id)

  *** 事务支持 (一致性)
  * 事务型 (transactional): ACID
    Jim Gray 老爷子 (因事务方面的贡献而获得图灵奖): Transaction Processing
    . 事务、日志、锁、MVCC、提交、回滚 等等
    * TM, RM: resource manager

  *** 面向谁?
  * 面向 MySQL (Server / SQL)

# schematic & transactional storage engine (non-relational --> ++MySQL = relational)


*** 重要模块/组件:
Data Dictionary
logical tuple & physical record
B+-tree
Buffer Pool
TableSpace
```