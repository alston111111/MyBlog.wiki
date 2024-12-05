[video -- MVCC simple Introduction](https://www.bilibili.com/video/BV1wkiXYQE1M/?spm_id_from=333.999.0.0)

***

![pic__innodb_trx_mvcc](https://github.com/user-attachments/assets/5fa71ca7-2197-4a61-9db4-3f4a4e0f74e6)


```
################################################################
#### InnoDB -- MVCC
################################################################

################################################################
#### 问题路径
问题路径: (PS: [] 表示 本次关注的重点话题的所属路径)
  Fault tolerance (系统的容错)
    Fail-Fast (快速报错) + Multi-Copied (副本容错、快速切换) + [Transaction] (正确恢复)
    -- Transaction for Safety / Reliability. (安全性/可靠性/正确性)
      AC[I]D Properties.
      -- Isolation (隔离性 即 并发控制)
        Locking: (悲观)锁
        [MVCC]: 多版本并发控制
        OCC: 乐观并发控制 (Optimistic)
        ...
i.e. 容错 --> 事务 (正确恢复) --> 隔离性/并发控制 --> MVCC.


################################################################
#### 文档中的简称:
RV: ReadView. (读视图)
  读请求 根据其关联的读视图 (可以看做一个滤镜?) 来判断某个事务写入的数据是否可见.
MVCC system: A list of ReadView(s), ordered by RV.low_limit_no (后面会详细解释)


################################################################
#### MVCC: Multi-Version Concurrency Control 多版本并发控制技术.

################################
######## 问题与目标:
避免 读写、写读 冲突导致阻塞/等待.
e.g. 若一个事务A插入/更新一条记录 id=100, 则根据 2PL 协议 有: 事务A 将在写入前持有并一直持有 X-lock(id=100) 直至事务结束(提交或回滚);
在事务持有 X-lock(id=100) 期间, 事务B发起读请求 恰好会扫描到 id=100 这条记录, 若采用加锁方式，则应当尝试加 S-lock(id=100), 被 X-lock(id=100) 阻塞;

读写/写读冲突导致的性能将较差. 比如 对于>=RC 隔离级别的情况，同一对象的读操作必须等待该对象上的写操作的事务结束后才能继续.
更一般地，我们可以看以下的读写操作的冲突关系表格:
+-----------+-------+------+
| conflict? | write | read |
+-----------+-------+------+
| write     | yes   | yes  |
+-----------+-------+------+
| read      | yes   | no   |
+-----------+-------+------+
可知，只有 read-read 并发操作同一数据项时是没有冲突的。

我们可以想象 write-write 并发操作统一数据项的冲突是没办法避免的，必须有决策一个先后顺序 (i.e. 一种调度方案/结果)，但是 read-write / write-read 这两类冲突是不一定必须发生的。只要读取操作不要求一定读到的是最新版本的数据就不必构成此类冲突。
即 只要读请求被允许读取到稍老一些的版本，那么就不会在最新版本数据项上与写操作产生冲突。这就需要数据库系统对于数据存储上的多版本的支持。这就导致了 MVCC 技术的产生。
|MVCC 技术旨在 避免 读写、写读 冲突带来的性能问题.|
PS: 当然，要注意的是 单纯的 MVCC 技术无法保证调度的冲突可串行化，至少会出现 write-skew (A5. defined in ) 这种异常现象，因此需要结合其它并发控制手段来实现冲突可串行化 (另外的话题, 单独讨论).

################################
######## MVCC 的实现通常是基于|读视图|，读视图的实现有以下方式:
PS: 只适用于 >=RC 隔离级别的情况.
(1) 活跃事务列表快照;
  逻辑: 用户记录中存放写入它的事务ID, 若事务ID对应的事务在|某个时刻t|的活跃事务列表中，则|当时(时刻t)|的读请求一定无法读到该活跃事务(在未来将要)提交的记录版本.
  反之，若事务ID不在时刻t的活跃事务列表中 且 不超过当时已分配的最大事务ID，则表明该记录所属的读写事务已经完成提交，|当时(时刻t)|读请求可以看到
  PS: "可以看到" 是指 读请求是能够看到该已提交的版本的，但是并不一定会读到该版本 (一般来说会读到已提交的最新版本).
    RC 隔离级别: 每次读操作获取一次当时的 活跃事务列表 的快照;
    RR 隔离级别: 事务开始 或者 事务内首次读操作时获取当时的 活跃事务列表 的快照 并且 事务内后续读操作继续使用该快照;

(2) 基于时间戳/版本号;
  最常见的方式是: 对于每个事务都会获取2个时间戳/版本号: start_ts for BEGIN, commit_ts for COMMIT.
    其中 start_ts 也可能会作为 事务标识 / 读请求的 read_ts; commit_ts 也会作为 数据提交的版本号 (commit-version) 与数据一起写入到数据库中.
    read_ts > commit_ts(T): 读操作可以读取到某个事务T已提交的数据; 否则就看不到. (这里可以在数学上规定 commit_ts(active T) = +oo)
  当然具体 read_ts 取什么值主要是根据 读操作所在事务的隔离级别来设置的. 比如:
    RC    隔离级别: read_ts := get_ts() just before the read operation.
    RR/SI 隔离级别: read_ts := start_ts(trx of the read operation).

>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
MySQL-InnoDB 引擎中选择 |(1) 记录活跃事务列表| 的方式来判断记录版本对于读请求的可见性.
>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>

################################################################
#### ReadView (读视图)

MVCC System:
A list of (open) ReadView(s), ordered by create-time of RV(s), thus ordered by RV.low_limit_no

# 核心功能是: 给定一个 ReadView RV. 以及 trx_id, 判断该 trx_id 代表的事务所写入的数据能否被 ReadView 所看到. (可见性)
bool ReadView::change_visible(trx_id_t id);
//// typedef unsigned long long trx_id_t;

# ReadView: (详细解释见下)
  用于判断事务提交版本的可见性的成员变量:
    active rw-trx-list AS trx_ids, ordered by trx_id ASC.
    [up_limit_id (Low-water-mark), low_limit_id (High-water-mark)]: from active trx_ids.
  用于进行 undo log purge (已提交日志的清理: GC)的成员变量:
    low_limit_no: from trx_sys_t::serialisation_list.

# 创建逻辑:
整个全局的事务系统中存放了一些集合供 MVCC 系统使用.
当一个 RV. 被打开(创建)时 (类似池化分配方式)，获取当时事务系统中的一些信息的快照:
  * active rw-trx-list info.
    如上所述，就是为了判断 事务写入的数据版本对 RV. 是否可见.
  * smallest trx_no of Active&Committing trx's (commit_ts)
    如上所述，就是为了做 undo log purge 时提供一个充分性保障:
      根据此 trx_no, 小于它的任何 trx_no 对应的事务(已提交)的 undo log 都是可以被清理的.
      PS: 暂时不好理解也没有关系，在 trx-purge 文档中会作详细说明.

# 各个字段说明:
. active rw-trx-list AS trx_ids, ordered by trx_id ASC.
按 trx_id 排序以便能够二分查找; 只保存 trx_id 集合即可.

. [up_limit_id (Low-water-mark), low_limit_id (High-water-mark)]
. creator trx: 记录创建当前读视图的事务. 该事务肯定能通过它看到自己所写入的数据;

# 核心判断逻辑 @@ bool ReadView::change_visible(trx_id):
(0) 若 trx_id 就是创建该 RV. 的事务自己，则自己写入的数据对自己当然是可见的;
否则:
在该区间外的 trx_id:
  (1) 这肯定是已完成的事务 --> trx_id < up_limit_id, ..., (2) low_limit_id <= trx_id <-- 这肯定是 open RV. 当时看不到的事务
  (3) 特殊情况 -- trx_ids 集合为空 即 RV. 创建之时没有任何活跃的读写事务.
    --> 那么根据 数据所给出的 trx_id 对应的事务一定是已提交的.
(4) 在该区间内的 trx_id:
  需要检测其是否属于活跃事务列表 (rw_trx_ids: 可以是 id 有序的，这样可以使用二分查找).

# 具体场景:
一般一个读请求 (持有一个 RV.) 从B+-tree 叶结点中拿到的索引的用户记录，若是二级索引记录则可以通过 value (row-ref: ROWID / pk-val) 找到聚簇索引的记录，即行记录;
对于一条行物理记录，存储了系统列: trx_id, roll_ptr.
InnoDB 会先根据 trx_id 来判断写入该条物理记录的事务能否被 该 RV. (对应于某个读请求) 所看到;
如果能够被看到，则 OK (这就是当前能看到的最新版本: (i) 当前活跃事务自己写入的版本; (ii) 已提交事务写入的最新版本);
否则，就需要继续到该行的历史记录中去查找。历史记录是依赖于 roll_ptr 形成的 undo record 单向链表，将 B+-tree leaf record 以及 undo log 中的历史记录串联起来，顺序|由新到老|。
沿着这个单向链表去依次查找，直到查找到可见的最新版本，才返回; 或者 查不到当前 RV. 的任何可见版本，结果就等于 ROW NOT FOUND.
PS: (update) undo log record 记录都包含 trx_id & roll_ptr 字段，用于形成 单向链表 以及 提供事务ID以便判断可见性.

----------------------------------------------------------------
. low_limit_no: smallest trx_no in the trx_sys_t::serialisation_list (Active&Committing trx's, got trx_no.)
目的: 得到一个充分性的保证，即 若 trx->no < RV.low_limit_no 则 RV. (在创建时) 看到的是 该 trx 已提交.
==> trx's undo log 对于 RV. 是没有用的了.

假设在某个时刻t, MVCC 系统中 (整个事务系统中) 的 ReadView list 中，所有 RV. 最早创建的那一个 oldest-RV. 其 low_limit_no 可以给我们一个很好的性质:
@ t 时刻: 对于任何 trx: trx->no < oldest-RV. 都有: trx 被 oldest-RV. 认为是已提交的，从而 t时刻以及之后所有出现的 ReadView 都认为 trx 是已提交的;
==> 该 trx's undo log 对于所有 t 时刻以及以后出现的所有 ReadView. 都是没有用的了.
==> 这样，在 t 时刻以及之后的任意时刻，我们都可以对该 trx's undo log 进行清理.

==> 以在 t 时刻获取到的 oldest-RV. 作为一个界限 as purge_view，oldest-RV. low_limit_no 以下的所有 trx_no 对应的 trx，其 undo log 都是可以被清理的对象.
随着时间的推移，这个 界限只会提升，不会回退，因此 purge 操作的依据的正确性是能够保证的。

# 该字段说明:
在获取读视图的时刻，涉及 trx_sys_t 2个重要列表: rw_trx_ids (上面已讨论), serialisation_list.
其中 serialisation_list 中的所有事务也算作 rw_trx_ids 中的一部分 (子集)，只不过这些事务处于 """active&committing 阶段 got trx_no."""

对于 no. 序列，在 trx_no 这个角度来看是"紧密"排列的，表明了事务当时的提交顺序.
serialisation_list 列表中的两个相邻事务之间，不会再有 trx_no. 有的值只能是 trx_id (active )
[no.,...no.][id,...,id][no.,...no.][id,...,id], ..., [id,...,id][no.,...no.]

这个部分: maybe TO-BE-CONTINUED in trx0purge.

END
```