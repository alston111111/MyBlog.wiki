################################################################
################################################################
#### Topic: 事务简介 (Brief)
################################################################
################################################################

我们可以沿着这个顺序来简要看一下 `事务` 这个概念以及 `事务处理` 相关的事情:
1. **why?** 为什么需要事务这个概念以及事务处理技术?
2. **what?** 事务到底是什么? `ACID`?
3. **how?** 事务是如何实现的? (或者至少说 事务的实现依靠哪些元素、模块、组件?)
4. **Summary** of the above.

################################################################
#### Why?
################################################################

#### TP System(s) (Transaction-Processing)
* system:
  `TP system`, `AP system` ==> `HTAP (Hybrid Transaction & Analysis Processing) system`
* TP system VS. AP system:
  * `交易型系统` 存储第一手用户行为数据 VS. `分析型系统` 将交易型数据转换为适用于高效分析查询需求的方式存储;
  * Traditional Method: `TP --> AP by DTS (Data Transfer Service) & etl`
  `TP1, TP2, TP3 --- DTS ---> AP system ---> analysis & queries.`
  `传统方式是 TP 系统通过数据复制组件将数据异步复制到 AP 系统中，供上游进行分析、查询.`
  * HTAP system: (e.g. TiDB, ...)
  ```
    TP subsystem (Row-store Cluster) ----> internal replication ---> AP subsystem (Column-Store & Compression & ...).
    e.g. TiDB Cluster (with tikv cluster) --> TiFlash Cluster;
  ```
    > 依靠整个系统内部的复制机制将 TP 子系统的数据复制到 AP 子系统中;

* **Q. 只有TP系统需要事务处理吗?**
```
. AP system also requres Transaction Processing.
  hbase ?, greenplum (based on PG), ...
. K-V or other kind of storage system also requires TP. (i.e. not only Relational-DBMS)
  e.g. rocksdb: A transactional K-V storage system.
  --> 作为构建其它存储系统的一个基石，比如 MyRocks / 分布式存储系统 如 TiDB 等.
```

**TP system:**
![abstraction of transaction processing system](Figure_1.1__abstraction_TP_system.jpg)\
![Figure_1 1__abstraction_TP_system](https://github.com/user-attachments/assets/e29fda14-602e-4207-a9c9-bcfa5a0b7928)

![About TP System](TP_system__stmt.jpg)\
![TP_system__stmt](https://github.com/user-attachments/assets/b26721cf-623f-48de-9e08-424948789c43)

```
. TP system: user <--> client <--> application <--> database
Transaction 的作用域 贯穿了整个访问链条，而不仅仅是 database.

. TP 系统提供了一种 便于应用程序的编程、执行、管理的工具。
. 事务的实现使得上层模块无需再为了保障一致性、正确性等ACID特性而自行实现一套机制;

. TP system transactions: relatively short-term transaction with simple SQL statements; (也会有一些 批量型事务、计算/分析型事务)

* 自己的一些理解:
. **Consistency:** be consistent with sth. (这是一个有参照物的概念，即: 和什么保持一致)
A correct state of the system should be consistent with a predefined set of rules/constrains (which should be satisfied).
. 一致性状态: 需要满足一系列约束条件. i.e. P(generalized-S) = true/1.
. **Transaction:** 就是为了保证系统状态 一直在正确的状态之间进行转移; (即使出错 也能最终恢复到正确的状态上)
```

################################################################
***Why transactions?***

* **Fault Tolerance (容错)**

![](Figure_3.4__failure_repair_cycle.jpg)\
![Figure_3 4__failure_repair_cycle](https://github.com/user-attachments/assets/b5d4c355-f8f9-450a-bc20-b9a4d64e91c2)

上图系统运行状态在故障角度的一个周期示意图。

**Faults,Error,Failure**

`Faults` (错误/问题，更倾向于内因) ==> `Error` (错误/差错，已经造成影响) / `defect` ==> `Failures` (故障)

需要对 Faults 进行分类，分别进行分析与处理;

**Faults**:

`Hard Faults` (系统/模块因此而无法提供服务，即陷入故障直到问题被修复) or

`Soft/Transient Faults` (偶然的/并未造成严重影响的错误，系统/模块并未因此而停止工作，可以在遇到并处理之后再进行问题的修复)
```
 ||
\\/
```
**Q. 如何提升可用性与可靠性?** 
**A. 减少故障发生的频率和影响时长.** 
  **发生频率**: 工程手段去尽量避免 设计、编码上的问题或者 `Bohrbugs` (可复现)，尤其是 hard faults;
    故障发生频率高会导致系统的一个运行周期内的 accomplishment 时长缩短，从而导致可用性/可靠性降低;
    `valid construction`: 提前预防或者解决;
  **影响时长**: 出现 soft faults (e.g. `Heisenbugs`) 时，通过系统本身的容错机制 (恢复机制) + 运维手段 让系统快速恢复;
    `error correction`: 事后处理;
PS: 系统在运行时能做的容错动作属于第二种，即 error correction，处理的问题主要就是 soft/transient faults.


 ||
\\/
**Soft/Transient faults**: *通过冗余的方式来快速恢复服务 (有另一个现成的备份结点顶上来);*
* 可以让系统发生 failure 然后再进行重启恢复 (recovery)，这里依靠事务来实现 recovery;
**处理方法:**
  . **`Failfast Modules` (short: error -> failure) + `Transaction` + `Redundancy`**?
  . `防御性编程`: 编程时，如果在某个点上有可能不符合系统预设的约束条件的情况，那么这种分支就尽量不应该被允许运行，而是直接让打印日志并让系统 coredump;
    一来减小问题带来的影响; 二来给开发人员提供debug信息，以便利于问题的修复;
    阅读数据库代码时，我们常会看到有 ASSERT 的地方，给人感觉一言不合就挂掉，这实际上就是一种防御机制，让问题尽快被暴露出来;
      ASSERT: 只是意味着某段逻辑的执行所要满足的前置必要条件或者后置必要条件;

 ||
 ||
 ||
\\/
* 1. Failures: Transaction Failure, System Failure, Media Failure.
  事务失败: by rollbacking / undoing the operations at run time.
  系统故障: by restart (crash) recovery (DataSet + log processing)
  介质故障: by 备份与恢复 (Image copy + log apply)
  A, B, C: --> A crashes ==> B leader serves, C ==> A --> A' --> {B, C, A'}.
故障的发生是随机的，发生时系统的每一个线程/进程可能停在任何一个点上，映射到数据库状态中就是系统状态可能处于任何一种状态下，这很可能是一个非一致性的状态;
重启之后需要将非一致性的状态先恢复到故障前的最新一致性状态，系统才可以继续提供服务，即接收新的请求(i.e. 新的状态变更);
恢复过程就是事务处理技术的一个核心部分;

* 2. Anomalies & Phenomenons during concurrent operations (异常与现象)
不做并发控制的异常现象:
Dirty Write: 两个并发写的冲突; --> 最最基本的保证;
  事务1: 写X = 100; 事务2: 写X = 200; 事务1-commit; 事务2-rollback;
  x: 100 --> 200; DIRTY WRITE;
Dirty Read; <--> Read Committed Level;
Lost Update;
Fuzzy Read; (不可重复读) <--> Repeatable Read Level;
  事务1: 读X = 100; 事务2: 写X = 200; 事务2-commit; 事务1: 读X = ?;
         lock read(X)      lock write(X) blocked,  X = 100; ==> RR
         <== lock read(X) until trx-end (commit);
         lock read(X) & unlock(X); ----> ... ---> X = 200; ==> RC
  前提: 基于悲观锁;
  MVCC: X: 100, 200


**==> `ACID's I(Isolation)`.**

* **`并发控制`**: 解决并发访问下的数据冲突与异常问题、一致性问题，这是也事务处理的一个核心部分;

################################################################


################################################################
#### What?
################################################################

PS: 我们以前讨论过事务这块，ACID 这四个属性教材等各类书籍里都有，但是定义给的是相对抽象的。如果能够配合例子加一些内涵的解释，就会更加易于理解。

**背景:**
*我们考察或者研究的一个对象是 一个系统 (system)，并且我们将该系统看做是一个状态机 (i.e. 自动机 automoton?)，系统的运行就是系统状态的不断跳转/转移。*



#### 事务 (Transaction) -- ACID

*典型例子: (转账)*
trx: A转账500元给B. (table: user_money, columns: {user_id, amount ,...})
BEGIN;
UPDATE user_money SET amount = amout - 500 WHERE user_id = ID_USER_A;
UPDATE user_money SET amount = amout + 500 WHERE user_id = ID_USER_B;
COMMIT;

**原子性(Atomicity)**: 最终要么都提交、要么都不提交, i.e. 0/1 OR "all or nothing".
  这是从用户角度来看待的一个性质。
  e.g. page-write: `half-write` due to non-atomic write & failure
  ==> How to recover?
  ==> **`LOG`**. Remember historical values and target values.
  Be free of side-effects.
  **Model: operation-tree.** (自己的一个想法: 一个逻辑操作的分解树)
  上层操作结点施加技术手段(逻辑) + 下层结点某操作的原子性 ==> 上层结点该操作才能具有原子性;
  叶子结点需要保证某操作具有原子性; (这个是根本)

**一致性(Consistency)**: 数据库层面或者应用层面的约束是一直为"真"(true)的，数据库系统的状态从一个一致性状态跳转到另一个一致性状态.
  *i.e. 这就是 一直在正确的道路上走 (每一步踩在石头上，而不是掉到水里)，这种方式实际上也就是系统一直保持某些不变性;*
```
  e.g. 转账过程前后，两个账户的金额总和不变 (可以叫 约束条件/一致性条件/不变性).
  e.g. 数据表某个二级索引的唯一约束是一直需要保持的性质.
```

**隔离性(Isolation)**: 并发控制，使得事务与事务之间具有一定的隔离性。
暂时先举例说明，这个话题也是很庞大的一个分支.
```
  e.g. 事务1: 正在操作对象X (写); 事务2: 尝试读取对象X的值;
    Q. 事务2 能读到什么值?
    A. 有几种情况:
      事务2读到 old value;
      事务2读到 new value;
      事务2读操作被阻塞，等待被唤醒后才能继续读取X的值;
```

**持久性(Durability)**: 已提交的事务所涉及的修改是一直处于已提交状态的。
```
  i.e. 已提交的修改是不能够回退的，体现的是状态的延续性; (一个系统不能丢已提交的事务)
```
  e.g. 假设有一个由三个副本 A,B,C 结点组成的分布式系统 S. 一开始 A 是 leader，如果 A down，那么 可以由 B (假设选择B为new leader) 顶上来提供服务;
    这时候，系统的写入 (状态的变更) 完全由 B 来接收，那么 由A切换到B的这个过程，B的新接受的事务 必须无缝衔接于 A 的最后一个已提交事务之后，即 B的首个新事务之前的那个事务必须是 A 的最后一个已提交事务;
    不能说，A的最后一个已提交事务 event-X 在B上是不存在的，而此时已经开始提供服务而接受新事物的提交了，这样的话 等于 在整个系统层面将 event-X 丢掉了。
    PS: 事务的有序性: 这里假设每个结点上是有一个序列化的事务日志，事务序列的顺序就按照事务的提交顺序 (有一个全局唯一的事务提交号 commit_no 来体现提交顺序)。

```
  //// 这个例子似乎不太合适 ?
  e.g. git commit 之后得到的新的commit是不能撤销的.
    只能是做一次这个commit的revert操作，但是revert操作也算作一次commit;
    或者 git rebase. 但是这种方式也并不是去撤销所谓的 commit，而是在先本地分支上退回到，重新提交，然后将之前的提交覆盖掉;
```

**COMMIT/ROLLBACK; --> commit point (should be atomic).**
```
==> A leader, B, C --> A down --> B leader, C
corner-case: A last committed trx 1001 is in B (1000)?
B --> 1000, (1001)?, 1002
==> A trx commit: A local commit + message/log replicated to B (durated).
```
*这里涉及一个状态的连续性 (个人认为是 持久性 的一种表现形式)*

**事务: 系统中基本的 |逻辑| 操作单元**
system = transactions sequence / set.
```
e.g. MySQL & InnoDB:
autocommit=1; SELECT ...; ==> AC-NL-RO-SELECT. (MVCC, NL, RO.)
RW, RO, DDL (...);
即使是一条单独的SQL语句，在数据库系统的服务端也会为其启动一个事务将其封装起来;
可见，事务是数据库系统中在保证ACID特性下的基本逻辑执行单元.

AC: auto-commit;
NL: non-locking;
RO: read-only;
```

在系统实现中，事务应当以一种 `transaction context` 的形式存在。
就像上面转账的事务的例子，BEGIN 启动一个事务之后，在内存中就分配了一个 事务对象，同时该事务对象也应持有一个具有 context 语义的对象。
这个 Context 广义上讲，不但包含内存中的一些描述事务状态的对象，比如 事务内所有语句执行后所持有的锁信息、事务状态 (RUNNING / LOCK_WAIT / ...) 等等; 而且还包含持久化的一些内容，比如 redo log, undo log 等等;


#### 事务模型 (Transaction Model)
这里先照抄部分书上的定义，但是暂时不做赘述。
`平板事务 (flat transactions)`: BEGIN ... COMMIT/ROLLBACK 形式的事务;
`带保存点的平板事务 (flat transactions with savepoints)`: 带有保存点，允许 partial rollback;
`链式事务 (chained transactions)`: 上一个事务的环境变量被自动继承到下一个事务的环境变量中. 比如 trx-read-only 等属性.
`嵌套事务 (nested transactions)`: 树形的事务结构，每个结点代表一个事务，根结点是最上层的事务.
`分布式事务 (distributed transactions)`: 在分布式环境下的平板事务或者以上其它类型的事务.
`多级事务 (multi-level transactions)`: 也类似一颗树，根是事务的总结点，下层是对象操作 (Object Operation) 作为子事务存在，对象操作还可以带有子对象操作结点，或带有一个或多个的叶子结点 (Page Operation).
e.g. 简化的两层事务: Transaction --> Object OOperation --> Page Operation.

```
MySQL & InnoDB 中实现了如下事务模型:
. flat transactions [with savepoints];
. chained transactions;
```

################################################################
#### How? 事务依靠什么实现呢? 怎么实现呢?
################################################################

事务处理存在于整个系统内，涉及系统的各个层次。比如说 一个DBMS，需要考虑以下几个方面:
C/S模型: client <--> server，session 就具有一个事务状态，比如 处于事务中 还是 空闲;
  这个状态是可以维护在 DBMS-server 端，维护在其 session 模块里，需要嵌入 事务上下文 的对象;
  e.g. 考虑如下时序:
    client 在启动一个事务 trx_A;
    client 执行了一些SQL语句; (占用RM资源)
    //// client 并没有提交事务 trx_A; 
    client 上再次执行 BEGIN;
    So what ???
      一种选择是 隐式地提交再次执行BEGIN时所在的那个旧的事务; (MySQL-InnoDB 就是如此)


##### SQL层: Transaction 概念与实现，实现了(带保存点的)平板事务及链式事务.
(flat transactions with savepoints & chained transactions)

e.g.
set read-only;
BEGIN;
======== save point 0
SQL1;
======== save point 1 (user-specified) <== ROLLBACK TO savept-1.
SQL2;
======== *** save point (implicit) <== partial rollback
SQL3;
-- crash; -- unique key violation;
e.g. INSERT a row --> [pk-insert OK, sk1-insert ok, sk2(uk)-insert NO!]
SQL3;
...


##### 存储层:

###### 事务系统:
```
这里描述的过程并不是很完整/完备，只是将核心接口的一些要点列出来，后续可以专门讨论事务启动、提交、回滚的问题。
* Transaction System
  Interfaces: Begin / Commit / Abort / Rollback;
  * Begin:
    分配事务对象; e.g. trx_t object;
    分配回滚段 IF 非只读事务
    分配事务ID: trx_id;
    分配读视图 IF TRX_ISO_REPEATABLE_READ;
  * SQL Execution:
    分配读视图 IF TRX_ISO_READ_COMMITTED;
    加锁 (表意向锁 & 记录锁);
    记录 undo log;
    记录 redo log;
    修改 page (会有 latch 保护);
    特殊路径: 加锁时可能遇到冲突，冲突 --> 锁等待 --> 死锁检测与处理;
  * Commit:
    更改事务状态;
    获取提交时序标识: trx_no (i.e. serialisation number);
      相当于确定事务提交的顺序;
    redo log flush 强制落盘 (如果系统设置为 事务提交时强制日志落盘 的话);
    释放各种资源: 锁、回滚段、读视图 等等;
  * Rollback:
    倒序执行事务内各个操作的回滚操作;
    释放各种资源: 锁、回滚段、读视图 等等;

* Purge System
  回收 unused historical data 以及 unused undo log;
```

######  日志与恢复系统 ==> A&D

传统数据库事务层的实现遵循 **`ARIES`** 系列论文，比如 InnoDB 实现;

```
////////////////////////////////
//// 此处内容为草稿，后面再详细整理与讨论.
////////////////////////////////
几个重要的协议:
WAL protocol: 预写日志，即 先写日志 (落盘)，再写数据页;
DO-UNDO-REDO protocol: ???
Fix Rules: fix the page until its read and update are consistent.
(not) Force / (not) Steal ???
```

**LOG System**
```
*** redo log: page-level operations;
  ** Physiological: (物理|逻辑日志)
    * Physical part: page-level redo log record;
      > redo log record header:
        <space_id, page_no> as page_id.
    * Logical part: operations within a page;
      > redo log record header:
        > log_type:
          MLOG_REC_INSERT/MLOG_REC_CLUST_DELETE_MARK/MLOG_REC_SEC_DELETE_MARK/MLOG_REC_UPDATE_IN_PLACE,  // 索引页的用户记录的修改日志，这种是 logical.
          MLOG_\[1|2|4|8\]BYTE/,MLOG_WRITE_STRING, ...  // 任何类型页面的某类value的修改，这种更加 physcial 一点.
          MLOG_UNDO_INSERT/...  // UNDO page modification
          ... ...
      > content: redo log record data(body)
        e.g. index page log record -- 结构化的、待写入的各个字段的值 经过编码;
*** undo log: historical data & operations; ==> MVCC.
  ** Logical: high-level operations on user records;
    PS: physical structure modifications are not involved. 不涉及物理结构的变更;
```

**Recovery System: (for restart recovery)**
```
*** REDO pass: physical page-level forward recovery
  physiological redo log apply: physical at page-level, logical within a page.
  ==> page_id, type, content --> parse & apply log to page: page operation (insert/delete a record).

e.g. InnoDB: undo log as undo pages in undo tablespace --> normal processing: redo log for undo page modification.

*** UNDO pass: logical operation-level backward recovery, finish the active transactions (either committed or uncommitted)
  transaction state: COMMITTED / ACTIVE;
  rollback the |uncommitted| transactions
    Uncommitted: 没有跨过 commit point. (事务提交状态 还不是已提交)
      事务状态: 有些是显示的 (ARIES论文中的描述)，有些是隐式的 (e.g. MySQL-InnoDB);
```

* 操作分层:
```
SQL layer: SQL-INSERT
Storage layer:
  logical ROW-INSERT (|undo log|)
  logical index-entry INSERT into B+-tree [for each index of the table];
  physical page-record INSERT (|redo log|) [for each index of the table];
```

###### 并发控制系统
由于此部分以及整体内容较多，这里先暂时很省略地做一些简单描述，后面可以单独详细讨论。

**Lock System:**
```
  2PL protocol (two-phase-locking) --> Strict 2PL
  table (intention) lock & record lock;

  Low-level: lock system implementation;
    lock table: given record key ==> find lock object (and its state) for that record;
    add_lock / release_lock /...
    lock_wait & deadlock detection;

  High-level: strategy in each access path (INSERT / UPDATE / DELETE);
```

**MVCC System:**
```
  . 给定一个事务的 trx_id，判断 该事务提交的数据是否可见;
  . core data structure: active transaction list ???
```

**分布式事务:**
```
依靠 分布式事务算法 (2PC or its variants (或其变种)) + 各个RM的本地事务的支持 来实现;
```


################################################################

################################################################
#### Summary
################################################################

问题汇总
1. why? 为什么需要事务这个概念以及事务处理技术?
```
* 事务是要在以下情况下发挥作用，保证系统运行的安全性.
故障恢复 (Failure Recovery): 事务失败、系统故障、介质故障
  事务失败: by rollbacking aborted trx's through undo log;
  系统故障: by restart (crash) recovery (DataSet + log)
  介质故障: by 备份与恢复 (Image copy + log apply)
并发控制 (Concurrency Control): 需要避免并发操作引发的异常现象，依靠可串行化 (Serializable) 隔离级别的并发控制。
```

2. what? 事务到底是什么?
```
可靠性/正确性的保证; 不会涉及存活性 (Liveness);
ACID Properties:
  A & D: redo log & undo log,
  I: 并发控制 (2PL, MVCC, ...);
  C: Transformations from one consistent state to another; constraints;
Properties: serializability,recoverability.
Transaction Context ? (like SoC (Spheres of Control))
各种事务模型 (Transaction Models)
  MySQL 支持 flat transactions with savepoints & chained transactions.
```

3. how? 事务是如何实现的? (或者至少说 事务的实现依靠哪些元素、模块、组件?)
```
事务系统 (Transaction System)
  Transaction System: Transaction Interface Implementation;
  Purge System: GC for unused older-version records;
日志与恢复 (Log & Recovery)
  Log System: redo log (write) & undo log (write & read for rollback)
  Recovery System: 
并发控制 (Concurrency Control)
  Lock System: locking for user records & SS2PL protocol;
  MVCC System: snapshot read; Not blocked by writes;
```
```
example: (1) Normal processing & (2) Restart Recovery.
```

################################################################
