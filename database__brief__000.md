```
PS: 即兴分享 MySQL 概况时的随笔.
数据库类型: K-V, 图数据库、关系型数据库 等等  数据模型角度

关系型数据库: e.g. MySQL
  分层: 客户端、服务端
    服务端:
      Server层 (服务、计算(SQL层))
        Communication Protocol
        Communication Module
          vio (virtual I/O): TCP socket, unix-socket, IPC, ...
            vio_read, vio_write, ...
        认证、鉴权 等等

        Connection/ Thread Pool
          socket ---- THD (thread) ---- OS thread (pool)

        SQL层: (关系型 -- 关系代数)
          parser: string (SQL) --> parse-tree ==> table, column, index fields, ...
          optimizer: parse-tree (--> plan-tree) ==> which index to use;
          executor: --> 存储层
          e.g. SELECT * FROM t WHERE id > 5 and name != ''; (id: PK)

        Replication Module: 分布式相关的一系列问题
          io thread, sql threads;
          async / sync replication;

      ---- handler 层: API --> xxx_init(), index_read, index_next, ...
      Storage层: e.g. InnoDB Storage Engine (schema: 表结构，但是没有关系型) ==> B+-tree ()
        one B+-tree for each index; (e.g. PK id: B+-tree, ---- id as key ==> row data as value)
          init: which tree?
          search:
            top-down search: index_read(): id > 5 第一条数据 (cursor) ==> leaf page (node) --> (user) physical record;
            scan (next next next ...): next iteratively;
              火山模型; 每次取一条处理一条，迭代处理;
              next_batch();
```