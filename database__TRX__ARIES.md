[video -- Series of ARIES Introductions](https://space.bilibili.com/3546765672319238/channel/seriesdetail?sid=4514899&ctype=0)

```
PS: 这一系列视频涉及若干内容:
. ARIES Recovery算法: Recovery 相关的问题路径;
. Failure & Recovery, Buffer Management Policies, Logging 这些话题之间的逻辑关联;
. DBMS (Database Management System) model: 以不同视角看待数据库系统;
. ARIES Recovery Algorithm -- WAL-based ==> Redo(page-level)-Recovery + Undo(trx-level)-Recovery;
  (作为现代单机版数据库所遵循的恢复算法，最后一个视频中的介绍稍显简单，是暂时不花太大篇幅去详细描述伪代码的算法了，但是基本步骤和每个步骤的思想是可以了解的.)
. ARIES-based (WAL) LSNs: DBMS 中的重要点位; (具有一定普适性，包括 MySQL-InnoDB 等系统; QDB 由于是内存库可能会稍有区别)
```

```
################################################################
#### AREIS protocol
<<ARIES: A Transaction Recovery Method
Supporting Fine-Granularity Locking
and Partial Rollbacks Using
Write-Ahead Logging>>

这是一篇关于 |事务恢复方法| 的论文，是传统单机版数据库实现时所依据的关键理论之一。
该论文给出了一整套的事务恢复算法，包含若干方面: 基本写入与恢复模型及数据结构、WAL、加锁、(部分)回滚、写入与恢复各个阶段的具体算法 等.
另外还有几篇相关的论文: ARIES-KVL (key-value locking), ARIES-IM (index-management), ARIES-LHS (linear-hashing-with-seperators)
ARIES-KVL: 专门描述基于 B+-tree 的索引结构下的加锁的算法 (并发控制)
ARIES-IM: 基于 ARIES-KVL + ARIES 发展出来的基于 B+-tree 的索引的 加锁+日志 的算法;
  即 在并发控制算法的基础上，基于 ARIES 日志与恢复协议 来推导出 B+-tree 索引管理所需要记录的日志类型与内容，综合 日志与并发控制 来提供正确的索引管理算法.

>> 这里主要是把 ARIES 算法要点整理总结一下，至于相关其它恢复算法的对比等还有待详细研究。
```

```
################################################################
#### 问题路径与概况
问题路径: (PS: [] 表示 本次关注的重点话题的所属路径)
  Fault tolerance (系统的容错)
    Fail-Fast (快速报错) + Multi-Copied (副本容错、快速切换) + [Transaction] (正确恢复)
    -- Transaction for Safety / Reliability. (安全性/可靠性/正确性)
      [A]CI[D] Properties.
      -- Atomicy (原子性) & Durability (持久性)
        [Logging] & [Recovery]
        -- Logging
          goal:
            -- for Atomicity: 核心是 需要记录 前镜像/历史数据版本, 这是回滚操作的依据 (back to 0/nothing).
              key point: recording the before image of an update.
            -- for Durability: 核心是 需要保证数据库状态不回退, 即使发生各种类型故障.
              key point: committed states will be committed forever, so as rollbacked states.
          types:
            [Redo Log]: the after image or normal operation.
              for Durability
            [Undo Log]: info to reconstruct the before image of the update(s).
              for Atomicity
        -- Recovery (for Failures)
          why?: multi-level (hierarchical) storage architecture.
            -- (volatile) in-memory storage VS. (non-volatile) disk storage
              内存(易失)数据与持久化数据之间的不一致可能导致持久化状态因系统故障/重启而丢失数据.
              LOG: log-buffer & log-files.
              DATA: buffer pool & tablespaces.
          Two-Parts:
            -- Normal Processing: 关键是记录日志 以便恢复时使用;
            -- Recovery: 根据运行时记录的日志将系统恢复到一致性的状态 而后才能正常提供服务;
            PS: 这两者形成闭环来保证系统运行所需满足的 Safety: 最终将处于一致性状态;
          types:
            Transaction (Failures) Recovery
            System (Failures) Recovery: 系统因故 (bug/crash / 非存储介质的硬件故障) 而重启需要进行的恢复.
            Media (Failures) Recovery: 存储介质故障导致数据丢失，只能使用备份来进行恢复.
              Full Image Copy + Incremental Log.
        ...

////////////////////////////////
i.e. 容错 --> 事务 (正确恢复) --> 原子性 & 持久性 --> 日志 & 恢复.
////////////////////////////////

PS: 当然原子性也需要依赖一定的并发控制来保证，比如 write page + write log 就需要在读写锁(latch)的保护下完成 (in a mini-trx).
```

```
################################################################
#### Keywords & Storage Model

## Keywords
Logging, Failures, Recovery
Latches, Locks
Buffer Management

## Storage Model
GLOBAL
  MasterRecord / LogAnchor: 存放 checkpointLSN
    作为恢复过程所需信息的源头, 存放在固定或方便获取的位置.
LOG
  log buffer: 日志的写缓冲区.
  log files: 日志文件，从日志写缓冲区写入到文件中.
DATA
  buffer pool (page frames in memory)
    LRU-list with certain replacement policies;
    * Dirty Page Table (DPT) (OR flush-list);
      脏页集合，都是需要写入并落盘到数据文件中 (待持久化).
  data pages on disk
TRANSACTION
  * Active Transaction Table (ATT)
    活跃事务集合，crash 时的快照 用于在恢复时构建运行时的现场并处理这些未结束的事务.
LSNs
  log
    LSN: 日志系统的最新 LSN;
    writtenLSN: 已经发生 write 操作的日志记录的最大 LSN;
    flushedLSN: 已经落盘的日志记录的最大 LSN -- 保证此前所有日志均已落盘.
  log_rec
    LSN: 日志记录的 LSN;
    prevLSN: 事务中的日志序列的倒序链表;
    undoNxtLSN: 事务中的日志序列的 undo 操作的链表; (指向下一个 undo 操作需要处理的日志记录)
  dirty_page(x)
    pageID
    LSN: 页面最新更新动作对应的日志 LSN，该日志不一定落盘，当然也就无法确定该 LSN 对应的更新效果是否随页面落盘;
    recLSN: 内存中的脏页在首次被写脏时候的 LSN;
  disk_page(x)
    LSN: 最后落盘时页面的 LSN，来自于 dirty_page(x).LSN (落盘时覆盖);

## Recovery-Path
MasterRecord --> checkpointLSN --> checkpoint --> DPT + ATT + FileMappings
DPT --> redoLSN --> redo-recovery --> apply each redo log record to corresponding dirty page;
ATT --> for each transaction --> rollback active transactions & commit prepared/committed transactions;

PS: 这其实就是恢复算法的粗略流程了.
```

```
################################################################
#### Logging

这里，日志是重启恢复时的依据.

## Log Types

我们从数据库系统的处理过程的分类来看对日志的需求有哪些.

Normal-Processing
  Normal-Update: 正向修改过程需要记录日志;
  Trx-Commit: 需要记录 commit-log-record 作为提交标记;
    PS: 有的 DBMS 实现上并没有记录显式的事务提交的日志标记，比如 InnoDB (有但是不够 explicit)
  Trx-Rollback:
    by undo log;
    write CLR (Compensation Log Record): write redo log of undo operation;
      因为回滚操作必须成功，回滚操作本身是无法再回滚的，否则就是 undo of undo == redo !!!
      用于当重启恢复时再次回滚时，遇到CLR则直到对应的 undo log record 已经被处理过，直接跳到更早一条 undo log record 进行回滚处理.
Failure-When:
  No Active Transaction:
    no dirty pages ==> Cool! no log needed for recovery!
    dirty pages to flush ==> recovery by redo log;
  Trx-Being-Rollbacked: recovery by undo log;
    maybe dirty pages: recovery by redo log;
  Recovering: All of the above.


## Logging Schemes
  Physical Logging (Value Logging)
    log record: {pageID, offset & length, old-value & new-value}
    记录 哪个页面的哪段字节序列 的新、老值 (字节串)分别是什么.
  Logical Logging
    记录逻辑操作: 哪个事务对哪个数据库对象进行了怎样的操作(增/删/改 & 写的是什么).
  Physiological Logging
    是前两者的折中.
    记录页面级别的操作，但是只是记录页内操作的动作，而非具体字节序列的位置、长度 和 新/老值;
      e.g. 页面内插入/删除/更新 某条物理记录，修改所涉及的字段信息分别是什么.
```

```
################################################################
#### Buffer Management

这里主要是考虑 事务提交与数据落盘持久化之间的关系.
即 如果要满足 Atomicity & Durability 就需要考虑 事务提交后，其信息如何能够被保证罗盘，哪些信息必须被罗盘，恢复时才能正确恢复.
Q. 核心是 如何能够代表事务提交的状态 落盘呢?
A. 事务写入产生的脏页全部落盘? OR 事务写入产生的一些信息 和 事务提交标记 落盘? (恢复时能够识别事务是否已提交)
前镜像信息落盘: 保证恢复时能够回滚未提交的事务，从而保证 Atomicity;
后镜像信息落盘: 保证已提交的事务在重启后仍然时已提交的;
提交动作必须是原子的，从而保证原子性;

这样就有了重要的问题: 脏页落盘策略的问题 -- 以及与事务提交之间的关系.

## Policies

TRX: BEGIN --------------------- COMMIT -------------->
        W(P1)  W(P2)  W(P1) ...    |
                    |              |
steal:      can flush some pages   | whatever
no-steal:   * cannot flush any     | can flush pages
force:      * must flush all pages | * must not flush any
no-force:   whatever               | can flush pages

"*": means the constraint about the policy.

# steal VS. no-steal
steal: 某个事务提交之前是否允许该事务产生的脏页 被 落盘.
  一般 DBMS 都采取这种方案.
no-steal: [约束] 不允许 事务产生的脏页在事务提交后再落盘.
  ==> 代价: 所有脏页必须先存储在内存中，待事务提交时才能落盘，这样就需要内存足够大.
  PS: 可以有一种优化方案，即将脏页临时落盘到某个临时位置，落盘时再将其写入到对应的 data pages 位置.
    这其实有点日志的味道了 (after image) 但是 是将目标页面值临时缓存到磁盘上，而非操作内容.
    ==> 这不就是 shadow page technique 所使用的方法嘛.

# force VS. no-force
force: [约束] 事务提交时(或之前)必须将该事务产生的脏页全部刷盘.
  i.e. 不允许事务提交之后才将该事务产生的脏页落盘.
  ==> 代价: 事务提交时可能会因需要强制将其所产生的脏页落盘而发生卡顿.
no-force: 允许事务提交之后再将脏页落盘.
  一般 DBMS 都采取这种方案.

----
## policy & its constraint about flushing pages before/after trx-commit.

TRX: BEGIN --------------------- COMMIT -------------->
        W(P1)  W(P2)  W(P1) ...    |
                    |              |
                    |              |
steal & no-force:
            can flush some pages   | can flush pages
                                   |
  WAL:                      * must flush log

no-steal & force: the most strict constaint.
            * cannot flush any     | * must not flush any
                                   |
                      * must flush all pages @ commit

"*": means the constraint about the policy.


# NO-STEAL & FORCE: 最简单的方式.
e.g. Shadow Page Technique. (based-on Copy On Write (COW))
约束: 给定某个事务A:
  (1) 事务A提交前不能将其产生的脏页落盘;
    ==> 需要足够内存存放 该事务的脏页;
    优化: 提前(临时)落盘但是不生效;
  (2) 事务A提交时必须将其产生的脏页罗盘;
    . ==> 提交必须等待脏页落盘完毕才能结束，会卡顿;
    优化: 基于上一点，减少生效所需要做的事情，从而加速提交过程;
    . ==> 基于(1)，事务A提交时不能将其它事务的修改落盘;
      e.g. 如果两个事务试图同一个 page，那么只能有一个 writer，其它事务将被阻塞直至 writer 提交成功或者回滚;
优点: 实现简单.
  不需要 undo log. 因为即使脏页写到磁盘临时为止，也只需要清理 临时目标脏页 (target new page).
    e.g. 这很像 MySQL 在线或离线改表/建立索引，需要先建临时表/临时B+-tree.
      成功后 切换新老表 或者 让新索引生效/可见，然后再删除老表 如果有的话.
      失败后 重启恢复时 无需动原有结构，只需要删除临时表/临时B+-tree 即可 (因为还未可见).
  不需要 redo log. 干脆都不需要 redo recovery，因为提交后就状态全部都干净了.
    i.e. 这类似于 presumed abort 方式，在恢复时 发现没生效就应当回滚;

粗略地说，维护两个东西: (1) root page: page table Pointer; (2) master/shadow page table: pageID --> pageAddress
  在事务运行过程中，将写操作修改后的页面先存入磁盘，并且生成相应的 shadow page table;
  事务提交时，只需要修改 root page，将 page table 指针指向 shadow page table 即可.
    约束: 提交时修改 root page 的操作必须是原子的. (atomic commitment)

# STEAL & NO-FORCE: 性能最好的方式.
e.g. WAL protocol. (一般 DBMS 选择这种方式)
通过记录日志的方式来解决 shadow page technique 方式的缺点:
  事务提交成本大: 需要落盘的内容包括 shadow page table, root, unflushed shadow pages;
  这也会造成页面碎片化，破坏页面连续性 (key范围连续的多个pages位置过于分散);
  只允许单线程 write transaction (因为一个事务的提交不能将同一个脏页的其它writer事务的修改也落盘);

优点:
  事务提交与脏页落盘之间没有约束条件.
    ==> 但是需要考虑事务提交与日志落盘之间的约束.
  需要强制落盘的时候，大概率只是日志落盘，这样避免随机化的多个脏页的落盘，而是转化为顺序化的日志落盘;
  允许多个 writer transaction (在都没有提交之前修改同一个页面);

约束:
  * WAL protocol: 日志落盘前对应的对page的修改不能落盘;
  * force-log-at-commit: 事务提交时必须将其对应的日志全部落盘;
    在日志存储的2层架构下 (log-buffer --> log-files)，一般在平时就会定期去将日志落盘，这样就减小了事务提交时的日志落盘成本;
    存在如下一些情况: (约束是宽松的)
      事务A提交因需要将日志落盘到某个点位 而将事务B的日志也一起落盘;
        ==> 顺便减小了 事务B提交的成本.
      由于事务B的日志提前落盘，导致事务B提交前有可能它所写的脏页也会落盘;
      事务B的脏页落盘可能会导致同样在某个脏页写入的事务C的操作一起随脏页落盘;
        ==> 允许多个 writer transactions 的存在.


## fix(pin) & latch
page.buf_fix_count++ & latch the page (S/X-lock the page).

buf_fix_count: 内存中 page frame 所被线程使用的引用计数.
  > 0 时表明正在被使用，不能被淘汰出去. == 0 时才能被选择为 victim 淘汰出 buffer pool.
page latch: S/X-latch 读写锁(信号量) 属于系统内部使用的一种源语 (primitive)
  用于保护系统内部的内存数据结构，相当于提供对代码临界区的保护;
  临界区的代码逻辑完全由程序员决定;
  既然由程序员决定，那么就可以且应当避免死锁; 手段是需要严格规定不同类型对象的加锁顺序;
  e.g. 若需要只读某页面x的内容且允许其它线程读取该页面的内容，则 S-latch(page(x)); 否则就需要 X-latch(page(x)).
  e.g. write & fsync page(x) to disk file: S-latch(page(x)). 因为这本质上是只读该页面的内容，只不过将其拷贝至磁盘文件中.
  e.g. read page(x) from disk to buffer pool: X-latch(page(x)). 因为这是需要将磁盘上内容拷贝/写入到指定的 page frame 空间内，因此这段空间需要被排他地保护起来，直至 read 完成.

VS. lock (of logical objects)
  施加 在事务内对系统内面向用户的逻辑对象 的保护.
  系统的用户能够看到这类锁的情况.
  与用户之间存在交互性.
  是长期的锁. 一般来说，作用域一般是从加锁开始到事务结束 (2PL) 或者 完全由用户控制何时加锁、何时释放;.
  会收到死锁的影响，而死锁的产生也取决于用户的行为;
```

```
################################################################
#### Checkpoint

为了使系统重启后，不用重新将所有历史上的日志都扫描和处理一遍，就需要给一个界限: 从哪里开始处理日志来完成系统的重启恢复?
这就是检查点 (Checkpoint) 的作用.
一般来说，会通过 定时做 checkpint 或者 某些情况下强制做 checkpoint 来推进 下一次重启恢复处理日志的起始位置.

PS: 严格来说，应该是 checkpoint 并不是直接就是 日志扫描的起始点
  而是它包含了能够确定 开始扫描日志的起始点的信息，系统可以通过 checkpoint 将起始点 recovery-LSN 计算出来.

Full Checkpoint: Block the DBMS and then take the checkpoint.
  消费掉所有需要处理的内容
    清空 Active Transaction Table
      阻塞所有新开始的事务;
        ==> 不会有因新事物的写入而产生的新的脏页;
      等待所有已经存在的活跃事务的结束;
        ==> 这部分可能会继续产生脏页;
    清空 Dirty Page Table
      将所有脏页落盘;
        ==> 等待 ATT 被清空后，所有要处理的脏页都在这里了;
  写检查点类型的日志记录: checkpoint (marker) 并将其强制落盘;
  END

Fuzzy Checkpoint: non-blocking checkpoint (asynchronous)
  BeginChkpt: 这只是一个标记，该条日志记录的 LSN 就是所谓的 checkpointLSN
    一个完整的 checkpoint (i.e. EndChkpt 日志记录已经落盘) LSN 将被记录在 DBMS 一个特殊的位置上，该位置称为 MasterRecord. (某些书中称作 LogAnchor)
  EndChkpt: 记录恢复时所需的必要信息 (信息量可能使得 EndChkpt 不只是一条记录而是多条记录)
    checkpointLSN: LSN of BeginChkpt record.
    Dirty Page Table: Snapshot at BeginChkpt record.
    Active Transaction Table: Snapshot at BeginChkpt record.
  between BeginChkpt and EndChkpt:
    log records ==> 可以知道 BeginChkpt, EndChkpt 之间有哪些 new dirty page(s) & new active transaction(s).
    这部分的增量 + EndChkpt 所记录的 BeginChkpt 时的基准全量 ==> 这次完整 checkpoint 之前所涉及的 DPT + ATT.
      可以用于恢复.
```

![](pics_paper_ARIES/recovery__checkpoints__101.jpg)
![recovery__checkpoints__101](https://github.com/user-attachments/assets/1f020ff8-ac6b-4123-9886-7de2fb3cb189)


```
################################################################
#### Data Structures

Log Record(s)
  LSN: as the log record ID. 严格单调递增.
  type:
    'update': 正常写入操作对应的日志记录.
    'CLR': 回滚时 每个 undo operation 对应的逆过程的日志记录 (补偿日志记录)
    'prepare': commit protocol-related record.
    'OSfile_return': 非事务产生的日志记录 (low-level operations on internal structures)
  transID: 如果该日志记录是由某个事务产生的，就记录该事务的ID.
  prevLSN: prevLSN 就是将某个事务记录的所有日志关联起来的单链表指针，顺序是由最新到最老.
    对于事务产生的日志记录，需要将这些日志串联起来形成一个顺序的链表。
  pageID: 页面标识.
  undoNxtLSN: 仅用于 CLR.

Dirty Page Table (DPT)
  pageID
  -- pageLSN(x): newest LSN written to the page (in-memory).
  recLSN(x): recovery LSN, i.e. oldest LSN about the first modification of clean page x.
    首次将该页面在内存中写脏的操作 所对应的日志 LSN.
    (> 0 if the page is dirty in memory)
Active Transaction Table (ATT)
  transID: 事务标识.
  status: {'U': unprepared (i.e. active, to-be-rollbacked), 'P': prepared}
  lastLSN: 该事务最近记录的日志 LSN.
    从这个日志记录开始可以倒推出该事务所记录的所有日志 (by log_rec.prevLSN).
```

```
################################################################
#### NORMAL PROCESSING

## Normal Updates
BEGIN -- updating the page.
  fix & latch the page (in X-mode for updating it);
  -- under the protection of the latches.
    lock the records to be accessed;
    perform the update;
    log record is appended to the log & get the LSN;
    write log record LSN to page.LSN field (in buffer-pool);
  unfix & unlatch the page;
END

PS: the locks on the records should be released by transactions at their ends. (due to 2PL)

## dirty pages written & flushed to disk
BEGIN -- flushing a dirty page.
  fix & latch the page (in S-mode for flushing it to disk);
    write the page to the file (write(...));
    fsync the file;
  unfix & unlatch the page;
END

## ROLLBACK
简单来说，对于某个事务，就是一个循环:
  每次回滚一条 undo 日志记录;
  记录该 undo operation 所对应的 CLR;
直到:
  回滚到指定的 savepoint 或者 没有指定的话将整个事务全部回滚
```

具体参考一下 ROLLBACK 过程的伪代码图片
![](pics_paper_ARIES/ARIES__fig_08_rollback.png)
<img width="582" alt="ARIES__fig_08_rollback" src="https://github.com/user-attachments/assets/779558cd-cc02-47c6-a219-9638d67adfa2">

```
################################################################
#### RESTART-RECOVERY
## abstraction
ARIES 将恢复过程分为 3 个阶段: restart-analysis --> redo-recovery --> undo-recovery.
基础: 基于 WAL 来设计的恢复算法.
```

![](pics_paper_ARIES/ARIES__fig_13.png)
<img width="490" alt="ARIES__fig_13" src="https://github.com/user-attachments/assets/113b424d-d494-49f1-b995-e7ad4f97b81f">

<img width="480" alt="ARIES__fig_09_restart_procedure" src="https://github.com/user-attachments/assets/1e6724de-0318-4505-ab59-7b04c0c59524">

```
# Steps:
Analysis: 读取 WAL 来分析出 在系统崩溃时的 DPT (dirty pages), ATT (active transactions) 两类信息.
  分析结束后，根据 DPT 计算出 Redo 恢复过程要扫描的起始日志 LSN: redoLSN.
Redo: 顺序从 redoLSN 开始，扫描所有 redo log records 并将日志幂等地应用到对应的页面上.
Undo: 倒序从 ATT 中回滚所有未提交的事务;

# Pics
示意图: (checkpoint 是一个抽象的点)
```
```
MasterRecord
      |
      |            +----------------------------------+
      |            |                                  |
      |            |           +----------------------+
      |        [minATTLSN] [minDPTLSN]                |       Crash
      |            |           |                      |         |
      |            V           V                      |         V
      |      ------@-----------@----------------------@---------X------------>
      |                                              [C]
      |                                               ^
      |                                               |
      +-----------------------------------------------+

[C]: checkpoint
[minDPTLSN]: min LSN in Dirty Page Table during checkpointing.
  i.e. start point for [page-level redo-recovery]
DPT: Dirty Page Table -- used for redo-recovery
[minATTLSN]: min LSN in Active Transaction Table during checkpointing.
  i.e. start point for [trx-level undo-recovery]
ATT: Active Transaction Table -- used for undo-recovery
```

```
我们将 Checkpoint 展开为 fuzzy checkpoint 的实现方式，就如下图所示.
```

```
MasterRecord
      |
      |            +----------------------------------+
      |            |                                  |
      |            |           +----------------------+
      |        [minATTLSN] [minDPTLSN]                |       Crash
      |            |           |                      |         |
      |            V           V                      |         V
      |      ------@-----------@--------------@-------@---------X------------>
      |                                      [C]....>[*]
      |                                       ^
      |                                       |
      +---------------------------------------+

[C]: Begin of fuzzy checkpoint
  i.e. checkpointLSN -- start point for [restart-analysis phase]
[*]: End of fuzzy checkpoint -- Contains DPT, ATT, File-Mappings.
[minDPTLSN]: min LSN in Dirty Page Table during checkpointing.
  i.e. start point for [page-level redo-recovery phase]
DPT: Dirty Page Table -- used for redo-recovery
[minATTLSN]: min LSN in Active Transaction Table during checkpointing.
  i.e. start point for [trx-level undo-recovery phase]
ATT: Active Transaction Table -- used for undo-recovery
```

```
## Algorithm

# Anaysis Phase
从数据库系统的固定位置获取到 MasterRecord (Jim Gray 书中称为 Log Anchor)
  从中拿到 checkpointLSN.
  初始化 recv-DPT, recv-ATT 两个容器 均为空 (empty).
从 checkpointLSN 开始扫描日志序列
  CASE 事务结束标记: 将事务信息从 recv-ATT 中删除; (事务已结束)
  CASE End of checkpoint: (DPT, ATT 快照 @ begin-checkpoint)
    将该记录包含的 checkpoint-DPT 全部加入到 recv-DPT;
    将该记录包含的 checkpoint-ATT 全部加入到 recv-ATT;
  CASE 常规日志记录:
    将所涉及的事务信息 加入到 recv-ATT，状态为 Active OR Unprepared;
    将所涉及的事务信息 加入到 recv-DPT;
  CASE 事务状态标记 commit/rollback:
    按照标记记录事务结束的标记并从 rect-ATT 中删除该事务;
```

更详细参考图片:
![](pics_paper_ARIES/ARIES__fig_10_restart_analysis.png)
<img width="522" alt="ARIES__fig_10_restart_analysis" src="https://github.com/user-attachments/assets/c209da0d-752a-4e1b-bd0a-49c2a49c7c2b">

```
# Redo  Phase
从 redoLSN 开始扫描所有日志，只关注 redo log ('Update' OR 'CLR') 部分，对于每一条 log_rec:
  IF log_rec.Type == ('Update'|'CLR') && log_rec is Redoable
    && log_rec.pageID in recv-ATT
    && log_rec.LSN > disk_page(log_rec.pageID).LSN
  THEN apply log_rec to page(log_rec.pageID);
  END-IF
该过程结果，可以做一次 checkpoint.

Redo 恢复阶段由于是针对每个 page 做恢复，因此是理论上是可以并行的.
并且在此阶段即使再次 crash 也没关系，因为 redo log apply 是幂等的.
```

更详细参考图片:
![](pics_paper_ARIES/ARIES__fig_11_restart_redo.png)
<img width="495" alt="ARIES__fig_11_restart_redo" src="https://github.com/user-attachments/assets/01cde939-c6f4-4546-9df4-0ab6dfa0baa1">

```
# Undo Phase
循环访问 recv-ATT 表，每次取出 UndoNxtLSN 最大的日志以及对应的一个活跃事务trx:
  简单来说是进行一次 undo 操作 并记录 CLR 日志记录;
  //// 注意，每次迭代并不是处理一个事务，而仅仅处理一个活跃事务的最近待处理的 undo log record.
直到: recv-ATT 为空
```

更详细参考图片:
![](pics_paper_ARIES/ARIES__fig_12_restart_undo.png)
<img width="489" alt="ARIES__fig_12_restart_undo" src="https://github.com/user-attachments/assets/b6f2b647-f3b6-43bb-b61b-1f68fba0cd6c">

```
#### MySQL-InnoDB undo log VS. ARIES (DOING ???)
Redo Log: 与 ARIES 中的 redo log 是一样的方式;
Undo Log: 不同于 ARIES 中的 undo log (undo-redo log)
  存放方式:
    InnoDB 将回滚所需的 undo log 与 redo log 分开存放:
    采取存放到 undo tablespace 中的 undo page(s) 的方式，等同于数据页面来进行处理;
    undo page(s) 与 index pages / system header pages 一样，会被加载到 buffer pool 中进行处理，然后再刷回磁盘;
  变更方式:
    undo logging 动作本质是进行 undo page 变更 (添加或删除undo log record 或 修改 undo header 状态)，因此也需要记录 redo log;
  
Commit-Record 实现
  没有显式的记录事务提交的 commit-record 标记;
  提交的持久化标记是存放在 trx's insert&update undo log header
    -- 确切地说是: insert&update segment header -- state 字段.
      事务提交时，该字段将被更新，在重启恢复时会根据该字段来判断事务是否处于[已提交/未提交(活跃)/未决].
    Q. 如何保证同一个事务的 insert / update log 的状态的一致性呢? (都处于)
    A. 在一个事务(trx) 提交时，会启动一个 commit_mtr (mini-trx) 专门用于更新事务状态所做的 undo tablespace 的变更.
    这个 commit_mtr 中需要做的操作核心就是: 更新 insert/update undo segment header
    根据上面所述的 undo logging 方式，这个动作也是需要记录 redo log record(s).
    -- 原子性保证: insert/update undo segment header modification(s) 被包在一个 commit_mtr 中完成，以此来保证操作的原子性.
      -- 这里涉及到另外一个更底层的问题: mini-trx 保证它所记录的 redo log record(s) 是连续排列的，是一个原子日志组. 详见 mini-transaction 文档 (TODO).
CLR 实现: 没有显式的所谓 compensation log record.
  ARIES 算法中 CLR 同等语义的实现在 InnoDB 是存在的，即:
    当进行 undo 操作时，是关于 row / B+-tree 的逻辑操作。也需要记录 redo log，这里涉及2方面:
      一方面，需要对 B+-tree 进行操作 (undo operation) 并记录相应的 redo log.
        但是，要注意的是: 回滚动作涉及的逻辑操作不会记录 undo log.
        Q. why NO undo log for undo operations?
        A. undo operations can not be undone, but must be done successfully and redo-able.
      另一方面，需要对 undo log 进行修改，因为回滚动作需要消费掉 undo log record. (在事务内按倒序进行处理)
        -- 答案就在这里: InnoDB 采取的是延迟更新所谓 log_rec.undoNxtLSN 语义的字段.
          释放一个 undo page.
        Q. 如果一个 undo page 包含若干 undo log record(s)，那么回滚几条日志后 系统 crash，重启后不是白处理了?
          而且已经被回滚的部分 如果已经记录 redo log 并持久化，也有可能进行索引页的落盘操作，那么如果进行重新处理 由于是逻辑操作 会不会有冲突呢?
        A. ???
```
