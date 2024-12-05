[video -- Important LSNs based on ARIES](https://www.bilibili.com/video/BV1BSzUY3EgX/)

***

![recover__redo_log_LSNs__model](https://github.com/user-attachments/assets/eae362a4-7969-4c07-b466-ba72321203eb)

```
#### My Model of Important LSNs
这是我之前个人为了理解方便而自己复述总结的一个(部分)模型，目的是描述并尝试理解 (推导) 数据库系统中的几个重要的 LSN 定位.
PS:
(1) 这里给出的模型及逻辑是稍微宏观而抽象一点的，旨在能够有逻辑地理解一个核心的逻辑框架 (减少记忆成本)。而将其具体化后还会有很多的细节及其严谨性需要讨论。
(2) 这里仅给出了 redo-log LSN 相关的点位. 对于 undo-log, 需要事务系统涉及的一些点位.

* 资料:
压缩包里的图片 + 根据这些图片制成的PPT.
按顺序浏览压缩包的图片或者浏览PPT 即可看到一个简单的演示.

#### 背景介绍:
此文档的阐述，可以作为一个理解 |ARIES 事务恢复算法| 的一个铺垫.
ARIES 事务恢复算法 是一篇经典的论文 <ARIES> 中所阐述的 数据库系统在满足恢复时的经典的算法及设计，主要是满足 ACID 特性中的 Atomicity 与 Durability. 并且还有关于某种数据结构的索引管理的相关论文 (属于 ARIES 系列)，包括 B+-tree 索引以及 hashing 索引的 并发控制算法 与 日志记录方式及恢复算法.
后续会有相关介绍，同时 与此相关的还有经典书籍: <Transaction Processing Concepts and Techniques> by Jim Gray. 内容的本质有一定的重叠.
传统的经典数据库系统的事务处理部分都是按照 上述理论文献来进行实现的。


#### 基本模型与概念:
首先，简化一下我们的模型。
将数据库系统的状态看做是由数据集与日志组成的。其中，数据集代表了系统当前的一个状态 (不一定是一致性的状态)，而日志代表了有史以来的操作记录。
假设数据库系统停止写入，此时将所有日志都应用到数据集中去，那么最终应当得到一个 完整状态的数据集，此时的所有日志都是可以清理掉的。这就是数据库系统的一个最终的一致性状态。
如果没有数据集，只有日志，理论上也是可以的，这并不影响系统的运行的正确性，(只是性能极差，因为需要从日志)

上述内容即 数据库状态 = 历史日志序列 + 当前数据集.

一般来说，比如:
数据集在数据库系统中的具体化的形式基本上是 表空间+页面 (tablespace(s) of pages)
日志在数据库系统中的具体化的形式就是 日志 (LOG: redo-log for forward processing & undo-log for backward processing)


随着日志的不断积累，应将其不断应用到某一时刻的数据集，形成更晚时刻的数据集。
这样也将会使得前面已经应用过的日志成为历史日志，或者 可归档日志，是可以归档或者清理掉的。
而那些还没有完全应用到数据集中的日志不能被删除，属于 在线日志.

当系统进行重启时，需要将状态先恢复到一致性状态后再对外提供服务。
恢复的过程就是应用日志到数据集，将日志全部应用完毕后，即得到一个满足一致性的数据集，而此时的日志序列已无用，可以全部被清理掉。之后再以一个"干净"的状态来提供服务。
如果没有任何额外的记忆，那么在启动时将不知道从何处开始来应用日志，这将导致需要2点:
(1) 需要保留所有的日志记录历史 (从系统初始化之后);
(2) 需要从头开始扫描并应用日志记录，当然已经应用过的日志无需再次应用 (幂等性);
但这样的缺点很明显: (1) 所需存储空间是无穷大的; (2) 启动恢复所需的时间是无穷长的.
这样就在系统中记录一个重启恢复所开始扫描的日志点位，于是引出了 检查点 (Checkpoint).

另一个问题是: 如何判断某条日志记录已经应用到数据集并持久化了?
答案就是为每条日志记录提供一个唯一的严格单调递增的时间戳来表示其时序，同时在数据集的存储单元中记录最后更新的时间戳，两相比较若后者小则还需要应用日志记录，否则就忽略。以此来满足日志应用操作的幂等性。
这个唯一的标识(时间戳)一般叫做 日志序列号，即 引出 LSN (见下).

LSN: (log sequence number) 用于记录日志记录的逻辑"时刻"，表明日志记录之间的顺序和唯一标识.
这里我们采用常用的 日志记录的首字节偏移量 (从0开始) 来表示 某条日志记录的 LSN.
LSN 是严格单调递增的，但是用到的 LSN 并非完全连续的 (因为如上所述，该值并非来自于自增计数器).
e.g. LOG: { log_rec:[lsn=123,145), log_rec:[lsn=145,168), log_rec:[lsn=168,183), ... }.

Checkpoint: 记录检查点旨在 减少系统在重启恢复阶段所需的工作量.
(from what point to parse the log records and apply them)
  形式: 以一条或多条日志记录的形式来表达 checkpoint.
  约束: checkpoint "之前"的所有日志都已经应用到并且持久化了
    附带: checkpoint "之前"的日志已经不再被在线系统所需要了 (理论上可以归档或清理).
  方式:
    Full-Checkpoint: quiesce the DBMS during checkpointing to flush all the pages.
      全量检查点: 属于同步完成. 让数据库系统的状态静止 (不处理写入请求) 而后将所有数据持久化然后再做 checkpoint.
    Fuzzy-Checkpoint: 异步完成. 不阻塞数据库的运行 (同时接收写入).
      模糊检查点: 在 checkpoint 记录中
      但是这种方式需要依赖另外的一些系统运行的约束规则，比如 WAL, .
END

PS: emmmm~ 看的时候觉得还有什么基本概念 需要补充的吗? 后续可以按需更新的哟~


#### (物理层)模型元素与结构:
LOG
  log_sys:
    log buffer (write-buffer): 外界将日志写入到 log-buffer
    log files: log-buffer 中的日志最终将写入到文件中.
      按照写入的步骤分为2步: write (to OS page-cache) + fsync (flush from page-cache to the file)
PAGE
  buf_pool
    page frames in memory
  tablespace
    pages on disk


#### 重要点位:
LOG -- log_sys (全局)
  lsn: newest LSN (or the next LSN to use) in log-buffer (in-memory).
  write_lsn: 保证该点位以前的 log-buffer 中的内容写入日志文件中 (保证完成 write(), 但不一定 fsync()).
  flush_to_disk_lsn: 保证该点位以前的日志记录已经确实落盘 (保证完成 log-file fsync()).
  约束:
    flush_to_disk_lsn <= write_lsn <= log_sys.lsn
    日志是线性的，顺序写入和落盘的:
      任意两条日志LSN不会重复;
      先写入到 log-buffer 的日志不会比后者更晚落盘.
  流水线: 写入到 log-buffer, log-buffer 写入到日志文件 (page-cache), 日志文件落盘 fsync.
PAGE
  页面点位
    buf_page
      LSN (newest_modification): 内存中的页面最新的写入操作对应的日志点位，只要有修改就更新此值.
      oldest_modification: 内存中的页面最老的写入，只在一个内存中的 clean page 首次被修改时记录操作对应的 LSN.
      PS: 注意，如果内存中脏页被写入到磁盘上之后，oldest_modification 应被清零; 当再次对该页进行一次或多次写入时，更新这两个点位.
        clean page 首次被修改后，需要更新2个点位，再之后继续被修改时 只会更新 LSN (newest_modification).
    disk_page
      LSN: 磁盘上的页面只记录一个 LSN. 该值是从该页面对应的 buf_page 落盘时写下来的，即来自于 buf_page.LSN (newest_modification)
    约束: disk_page(A).LSN <= buf_page(A).oldest_modification if NOT 0 <= buf_page(A).LSN.
  全局点位
    buf.low_water_mark = min(buf_page(any).oldest_modification if NOT 0) OR-ELSE log_sys->lsn if no-dirty-pages.
      PS: 该最低水位线是指 保证该点位之前的所有日志对应的操作均已随页面落盘，并且不存在未落盘的空隙. 这是一个|充分性|的保障.
      (1) 如果内存中存在脏页，那么直接取所有脏页的(内存中)最老更新点位的最小值 作为 页面落盘点位的最低水位线
      (2) 否则，所有内存 page frame 的最老更新点位为0，那么既然全是干净的，那就直接取 log_sys->lsn, 即 最新的点位 此前没有未随页面落盘的日志操作.
  约束:
    WAL:
      max(disk_page(any).LSN) < log.flush_to_disk_lsn.
SYSTEM
  checkpoint_lsn: 检查点的 LSN，该点位保证 该点位之前的 所有操作都已经应用到页面并且落盘 (即 操作的影响已经持久化).
  arch_lsn (archive): 可归档的 LSN 点位，在此点位之前的日志都不会被线上系统用到了，可以被从移除掉 (或归档 或清理).
  约束: arch_lsn <= checkpoint_lsn <= buf.low_water_mark


Summary of Constraints:
  global constraint:
    DB.arch_lsn <= DB.checkpoint_lsn <= buf.low_water_mark <= flush_lsn(any page A) = buf_page(A).oldest_modification <= log.flush_to_disk_lsn <= log.write_lsn <= log.lsn (newest_lsn)
  page   constraint:
    for any page A: disk_page(A).LSN < buf_page(A).oldest_modification if not 0 <= buf_page(A).LSN
```
END