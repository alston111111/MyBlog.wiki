Ref:\
[An-Brief-Overview-of-InnoDB](https://github.com/alston111111/MyBlog/wiki/An-Brief-Overview-of-InnoDB)


```
Abstraction:
1. Introduction of InnoDB core modules, divided into 4 quadrants.
  个人将 InnoDB 存储引擎的核心模块划分为4个象限: 横轴 -- DATA(RM)、TRX(TM), 纵轴 -- 逻辑层、物理层;
2. Trx: state change ==> Database System: [Trx, Trx, Trx, ...]
  强调数据库系统(自动机)的运行就是状态改变;
  状态改变是通过事务完成的;
  因此 数据库系统的运行可以看作是 (可串行化)事务序列;
  事务类型: 读写事务、只读事务、DDL事务;
3. Example(s) to connect all.

#### Introduction of InnoDB core modules

Horizontal-axis: Data (RM) & Trx (TM,LOG,CC)

RM: resource manager (资源管理器)
  Tablespace & InnoDB File system:
    fsp module: 表空间管理 -- 表空间、页、区、段 以及它们的分配/回收等管理方式;
    fil module: 提供对表空间进行管理和操作控制的内存对象 & IO请求发起与处理的入口与收尾(边界)
      InnoDB file system: fil_system_t (文件管理系统) --> fil_space_t (表空间) --> fil_node_t (文件)
    os0file module: wrapper of os file APIs (文件操作接口封装，使接口平台无关) & AIO (sub)system (异步IO子系统)
      API: open/close, read/write, fsync, fallocate, ...
      AIO subsystem: io-request-slots[] + 多线程消费 (执行 read/write);
  Buffer Pool: 分页管理方式下 表空间的页面在内存中的临时镜像
    对它们进行管理和操作控制 & 持久化页面的操作的入口;
      LRU-list, free-list, flush-list (dirty pages), page hash for search.
    满足 fix-rule; 结合 log module 实现 WAL protocol;
  B+-tree (btr module): 属于一种树形的 access path (method).
    用户记录的操作 (for leaf node): b-tree-level 增删改查;
    结构性操作与管理: btr-page-split/merge, btr-page-reorganize, ....
    自适应哈希索引: AHI (Adaptive Hash Index). 作为提供根据key值搜索到叶结点的一种启发式的快速搜索路径.
  page module: 索引页面的操作接口与实现、页面结构;
  record manager (rem module): 物理记录的管理、操作接口.
  row module: 逻辑行的各个场景的操作接口.
    表的行操作会转化为表的各个索引树 (btr) 的操作;
    接口包括各种类型的行操作: DML (增删改查), DDL, OLD-VERSION-rows, online-DDL-submodules, row0undo-submodules, row0purge;
  dict module: 数据字典 -- 以系统表的方式存储用户表的元数据;
TM: transaction manager (事务管理器)
  负责提供事务接口，控制事务执行过程及边界;
    Begin / Commit / Abort / Rollback 接口及实现;
    通过边界接口的逻辑控制来实现: 2PL protocol, force-log-at-commit, steal & no-force 等规则的实现;
  undo logging & undo log parsing & undo log 空间管理;
  GC: purge of committed undo logs 对于事务提交后其 undo log 的清理操作;
CC: concurrency control (并发控制: for Isolation [I])
  lock module: 锁管理器 -- 提供面向用户的表锁/记录锁的子系统;
    lock table: 锁的存储容器，用户搜索锁结构、锁冲突检测、锁队列;
  read module: (MVCC system) 提供读视图子模块与MVCC子系统 -- for snapshot-read;
  mtr module: (mini-transaction) 提供运行时对 buf-page 操作的临界区的保护机制;
    提供 ACI (没有持久化) 特性: mini-trx [start, commit] 范围内:
      对操作的页面加读/写锁(latch);
      操作页面 + 记录 redo log;  // page; index page, undo page, ... 各种类型页面;

  sync module: read-write lock 带 spin-wait 以及 sleep 的较为策略化的读写锁;
LOG: loggging for recovery (for Atomicity [A] & Durability [D])
  modules:
    log module: redo log 管理 & redo recovery;
    trx0undo/rec submodule: undo logging, 放在事务模块中;
  trx-level Recovery: during running time (正常运行过程中的事务的回滚或者部分回滚)
    by UNDO log & Trx-Rollback;
  system (restart) recovery:
    0th: analysis stage;
    1st: physical REDO recovery: page-level recovery during restart;
    2nd: logical  UNDO recovery: trx-level recovery during restart;

Vertical-axis:

Logical Layer:
  trx module (TM), lock module, read(mvcc) module, undo-log submodule;
  row module, btr (B+-tree) module, data (tuple) module;
physical Layer:
  fsp (tablespace) module, (index) page module, rem (index record management) module;;
  buf (buffer pool) module, fil module (innodb file system), os0file module (file API & AIO subsystem);
  mtr (mini-transaction) module, (redo) log module, sync module;


Other modules:
service module: core threadsat service-layer;
handler API module: handler APIs for MySQL-Server -- DML, DDL, locking, ...;
query graph module(s): Execution Framework -- InnoDB (上层逻辑操作的)执行框架;
  row-insert/update(delete), row-undo, row-purge, trx-commit/rollback;
  row-log/merge for online-DDL;
  InnoDB internal SQL execution;  (主要是对数据字典的操作, 在 InnoDB 内部抽象出一层简单的 SQL 语言来提供操作接口);
innodb-api module;
ibuf module (change buffer), gis (空间索引), full-text-search (全文索引), ut module (utility), ...

#### DBMS state changes: A Sequence of Transactions
这里主要是想说，数据库系统本身的运行就是由事务构成的。
早之前 我们提到过，事务是数据库系统状态变更的途径。实际上，个人认为: 一个可靠的数据库系统的运行应该是完全由可串行化的事务序列构成的 (面向用户而言)。

事务按照操作类型分类可以分为: 读写事务、只读事务、DDL 事务.
////
//// 以下是一些简要的解释说明，觉得暂时繁琐的可以只关注以上结论，因为后面我们主要是需要通过 某种类型事务的实例来 串联关于第一个部分所述的 core modules.
////
其中,
DDL 事务: 最终本质上就是针对 系统表的 读写事务.
只读事务: 一般来说是 系统允许用户特别声明该事务为只读事务 或者 是一条单独 auto-commit+non-locking+read-only SELECT 语句所等价于的只读事务.
  不需要 redo log: 因为只读事务不会更改数据库状态，因此不需要 redo log.
  可能需要 undo log: 只读事务可以操作(生命周期在会话内的)临时表，临时表需要回滚
AC-NL-RO-SELECT 这类语句就是依靠 MVCC 技术进行非加锁读操作的语句，就可以认为是被封装在(隐式)只读事务中的唯一一条语句。
PS: 这里的所谓"隐式"是指用户没有显式的启动一个事务，而是系统根据环境变量、语句类型及属性等因素而判定 可以/需要为其(暗中)启动一个事务来协助完成其执行过程。

#### Example(s) to connect all
我们以一个 |包含 DML操作 + SELECT操作 的读写事务| 为例来说明各个 core modules 是如何发挥作用的.
e.g. RW(read-write)-TRX in MySQL
具体参考时序图~
```
END