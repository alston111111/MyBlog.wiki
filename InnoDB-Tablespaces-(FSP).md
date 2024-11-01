
[TOC]

################################################################
# #### Abstract
################################################################
. 重点放在表空间存储结构、存储资源分配机制、典型使用场景;
. 由于时间、精力限制，一些细节暂时不去抠挖，比如 表空间的flags、各种类型表空间的细节 等等，笔记最后的参考资料有相对更加全面的总结~
. 暂时屏蔽一些底层函数的实现，集中精力在对表空间机制与逻辑的理解上;

```
PS: This is joke, huh? (typical index page structure, to be continued next time.)
+----------------+    >----------------+
|   Fil Header   |   /                 |
+----------------+--<                  |
|   FSP Header   |       WaaaSaiiii    |
+----------------+--<                  |
|   Fseg Header  |   \                 |
+----------------+    >----------------+
|   System Recs  |
+----------------+
|     ... ...    |
+----------------+
|   Fil Trailer  |
+----------------+
```

* **TableSpaces & Segments between Relations (tables) AND OS-Files**

![files & tablespaces & segments & relations](./ib__fsp__pics/JG__fig__multi_layers__space_alloc.jpg)\
![JG__fig__multi_layers__space_alloc](https://github.com/user-attachments/assets/94c4efa0-1621-4ac8-86e8-011227ed7112)


################################################################
# #### Recap: 表 --> 表空间 --> 文件
################################################################

```
  table ----------------> [index(es)]
    ||                        |
    ||                        |
    ||                        +------> |index| == |B+-tree|
    ||        logical object                        |root|
    ||              /\                        +------+  +------+
    ||              ||                        V                V
    ||              ||                  |internal|          |internal|
    ||              ||                +--+     +--+       +--+      +--+
    ||              ||                |           |       |            |
    ||              ||                V           V       V            V
    ||              ||              |leaf|      |leaf|  |leaf|       |leaf|
    ||              ||                            |
    ||            bridge ------------ |page| == |node|
    ||              ||                  A
    ||              ||                  |
    ||              ||                  |
    ||              \/                  |
    ||      physical structure          |
    \/                                  |
tablespace ------------> [page, page, page, ...]
    ||
    ||
    ||
    \/
  [file(s)]
```

```
* 表 --> 表空间:
  表 --> 索引 == B+-tree --> node == page --> tablespace:表空间
* 表空间 --> 文件:
  一个表空间存储在一个或多个文件中;
  如果是多个文件 (每个文件可被视为是页的一个序列)，也只是被视为可以按文件之间的某种(比如文件号等)顺序拼接起来的，这其实可以被视为逻辑上的单个文件;
  i.e. tablespace --> logical file --> physical [file(s) ...].
* node == page: 个人认为是连接 逻辑对象与物理存储结构的桥梁!
```

![Previous view on table-to-tablespace](pic__table__tablespace.jpg){width=1000;align="center"}\
![pic__table__tablespace](https://github.com/user-attachments/assets/f897adcf-c836-4a24-8041-6199234181d8)

![手画图作为参考](IMG_1451.JPG){width=1000 align="center"}\
![IMG_1451](https://github.com/user-attachments/assets/29dba92c-27b3-44ba-8f22-760efc68ac4b)

* 问题: 表对应的物理存储结构是怎样的?
**Q. `tablespace` 存储结构如何?** (本次重点，其余待定)

Q. `page` 存储结构如何?

+-- Q. 各种类型 `page` 存储结构如何?

+------ e.g. B+-tree (index) page, undo page, sys page, trx-sys page, blob page?

Q. `index record` (physical)  存储结构如何?

+-- `logical tuple` 数据结构如何? 如何与 `physical record` 对应及相互转化? 等等问题.


################################################################
# #### Basics and Overview of InnoDB Space and File(S)
################################################################

################################################################
## #### 几个基本概念: 表空间(tablespace)、页(page)、区(extent)、段(segment)
################################################################

![Tablespace Layout Overview](./ib__fsp__pics/tablespace_layout.png)\
![tablespace_layout](https://github.com/user-attachments/assets/96c9df13-7a5b-4934-b6e7-6ee2524c81c9)


**tablespace**: A sequence of pages.
>.
**作为存储逻辑对象的容器; 实现逻辑层与物理层的解耦，包括寻址空间的解耦**
将逻辑对象与具体的文件存储方式解耦，使得上层可以忽略 由tablespace所屏蔽的具体存储方式 (也可以是其它底层存储系统或存储设备);
...END

**page**: A sequence of bytes, usually 16KB, fixed-size.
>.
**组成表空间的基本存储单位，是数据记录的容器;**
  page_id: <space_id, page_no>
  page_type: {INDEX_PAGE|BLOB_PAGE|SYS_PAGE|TRX_SYS_PAGE|UNDO_PAGE|...}, prev/next-page_no
  ... ...
...END

**extent**: A set of contiguous pages. 
>.
**连续的固定大小页面绑定为一组，称为"区"，是表空间扩展、空间管理的基本单位之一;**
1MB = 16KB/page * 64 pages
(另外有一种是碎片页，不属于任何段，而是隶属于整个表空间)
. 好处: 提升分配效率、增加页面连续性
关于增加页面连续性: 比如，连续的页面一起分配给某个"用户"，该"用户"下次申请page还会从该页面申请.物理存储上连续的页面在上层业务逻辑上也可能具有关联性 ==> 降低连续寻址的成本.
==> 利用空间局部性: 同一个"用户"的同一个区下的页面有一定概率是在上层应用场景中有逻辑关联的; (个人观点)
...END

**segment**: A logical unit for storing user-oriented object(s).
>.
**(逻辑)段，用于存储面向上层的各种场景的存储; 每个段有一套自己的空间管理元信息，相当于逻辑上的资源隔离.**
每个段所管理的空间由2部分构成: 段内所管理的区，段内所使用的来自 FSP 碎片区里的页面.
段内所管理的区: 这些区的源头还是来自于 FSP free_list (extent);
碎片页: 当段所使用的页面数量 (消耗的空间) 非常小的时候，如果需要申请一个 free page，就可能优先从 隶属于 FSP (i.e. 不隶属于任何段) 的未满的碎片区中去申请 free page;
...END

```
PS: 可以类比 程序对内存的使用，和操作系统对内存的管理.
给程序使用的各种内存空间被划分为不同的逻辑段: CS(代码段),DS(数据段),ES,FS,...,SS(堆栈段)
==> 内存寻址: 物理层分页 + 逻辑层分段;
. 逻辑地址 --> 线性地址 (虚拟地址) --> 物理地址;
```


################################################################
## #### Basics
################################################################

### Space & File
e.g. 系统表空间在启动过程的首次初始化时(还没有任何数据文件)，根据设置将由以下若干个文件组成:
```
[mysqld]
innodb_data_file_path=ibdata1:50M;ibdata2:12M:autoextend:max:500MB
innodb_file_per_table=on
```
>\
tip: 1MB = 64 pages * 16KB/page.
ibdata1: #pages = 50MB / 16KB = 50 * 64 = 3200;
ibdata2: 初始化 #pages = 12MB = , 后续自动扩展 (每次扩展大小根据FSP扩展机制来定), 最大大小为 500MB (32000 pages);
\
使用独立表空间，默认创建表时都为每张表创建一个单独的 .ibd 文件，该文件就代表一个为该表提供存储服务的独立而完整的表空间.

. 8.0.x 中的表空间会分 shard，这块暂时没有看!;


**File Type**: LOG (redo log), **Tablespace**, Import, Temporary.
**表空间分类**: ??? (PS: 暂时先不扣这个细节了)
系统表空间/临时表空间
独立表空间/共享表空间
tablespace-flags: ??? (暂略)

**ibdata1**: (共享)系统表空间 (**space_id = 0**);
>存储 数据字典表(系统表)、各类系统页、IBUF (B+-tree)、DoubleWriteBuffer、可能的用户表的数据 等;

**.ibd**: 独立表空间，存储用户表的数据;

**undo tablespaces**: undo 表空间，存储 undo log，也是由 page 构成，只不过类型是 FIL_TYPE_UNDO_PAGE;

### Basic Page & Space Overview
#### Basic Page Overview:

```
PS: Another joke, huh? Do you like it?
                      >----------------+
                     /                 |
+----------------+--<                  |
|   Fil Header   |       DooouLLLLL    |
+----------------+--<                  |
|                |   \                 |
|                |    >----------------+
|     ... ...    |
|                |
|                |
+----------------+
|   Fil Trailer  |
+----------------+
```

![Basic Page Overview](./ib__fsp__pics/Basic%20Page%20Overview.png)\
![Basic Page Overview](https://github.com/user-attachments/assets/b5502fb5-58e0-473f-ad70-3c2435861bc2)

FIL_HEADER (38): 基本页头信息.
FIL_TRAILER (8): 用于校验LSN.

![Fil Header/Trailer](./ib__fsp__pics/FIL%20Header%20and%20Trailer.png)\
![FIL Header and Trailer](https://github.com/user-attachments/assets/761e8430-5256-44e0-b94b-5f7027261959)

**<SPACE_ID,PAGE_NO>**: 给定一个页面在内存中镜像的指针，可以知道该页面的逻辑地址，从而可以知道它在整个表空间中的位置，并能够根据此信息得到其所在的区、分组的序号以及相关元信息页面的坐标;
**(PREV_PAGE_NO,NEXT_PAGE_NO)**: B+-tree index page 中用作连接同层级的相邻结点的双向指针，形成同级结点之间的双向链表;
**Page Type**: 页面类型;
**Checksum**: 校验和，用于恢复时校验page是否损坏或发生半写，从而是否需要进一步的处理策略 (如 可根据 DoubleWrireBuffer 里面对应的页面 或者 忽略该损坏的页面);
**Last Modification LSN**: 最近更新该页面的 LSN (redo log record)，整个数据库系统一致性的满足需要保证一些约束条件，其中就包含页面的最近修改"时间"，可用于保证对页面应用 redo log 时的幂等性;
**Flush LSN**: 整个 InnoDB 实例中只有 系统表空间首个页面 此字段有效，是一个全局的字段，表明 该表空间文件被 flush 到磁盘上时的 LSN 点位至少是 flush_lsn;

#### Space File Overview:
![Space File Overview](./ib__fsp__pics/Space%20File%20Overview.png)\
![Space File Overview](https://github.com/user-attachments/assets/6682575d-8517-4631-8cc7-b85f8eef9587)

**说明: 主要先注意到 space 分组及页面/区排列的周期性**
>.
表空间 = 页的数组, 16KB/page;
表空间页面序列进行大分组: 1 group = 16384 pages;
连续页组成一个区: 1 extent = 64 pages;
extent_size = 16KB/page * 64 pages = 1MB;
所以可以得到: 1 group = 16384 pages / (64 pages/extent) = 256 extents;
group_size = 16K pages * 16KB/pages = 256MB;

>.
将表空间的页面分组后，每个分组包含 16384 pages = 256 extents;
每个分组的首个页面(0号页面)存储 该分组内的所有 (256) extent descriptors (XDES);
这个特殊的页面被称为: XDES page(s);
\
至于 IBUF_BITMAP page(s): 这个是 insert-buf 这个组件所使用的，需要记录每个页面的 ibuf 使用状态 (4-bits/page)，状态 bitmap 就附着在分组上 (分组的1号页面);


#### Space Overview:

这里只列举了常见的系统表空间和存储表数据的独立表空间 (file-per-table tablespace). 其余类型的表空间暂不赘述 (如 undo tablespace 将在事务这个话题中具体涉及).
##### ibdata1 file (system tablespace)
![System Tablespace Overview](./ib__fsp__pics/ibdata1%20File%20Overview.png)\
![ibdata1 File Overview](https://github.com/user-attachments/assets/d4a533e0-0c8a-4cdc-bcfb-aa7df5b635a2)

>.
FILE: ibdata1
0: FSP_PAGE | XDES_PAGE:  内定的特殊页面
1: IBUF_BITMAP_PAGE: 内定的特殊页面
2: FIRST_INODE_PAGE: 依靠 fsp_alloc_free_page 分配的 page
3: IBUF_HEADER_PAGE: IBUF头部页面: 旨在对非二级唯一索引记录的写入进行优化.
4: IBUF_ROOT_PAGE  : IBUF树根结点页面
5: TRX_SYS_HDR_PAGE: 事务系统头部页面
6: FIRST_RSEG_PAGE : 首个回滚段的页面
7: DICT_HDR_PAGE   : 数据字典头部页面
... ...
64-127 : DOUBLE_WRITE_BUFFER BLOCK1: 1 extent (1MB = 64 pages)
128-191: DOUBLE_WRITE_BUFFER BLOCK2: 1 extent (1MB = 64 pages)
... ...

>.
IBUF: 当非唯一索引记录进行写入(增删改)时，需要先读取 page 到 buffer pool 中 如果不在内存中的话，那么就需要消耗一次 read I/O for 16KB.
而可能需要修改的就是一条记录，这样需要消耗 I/O 把整个页面都读上来，这个 I/O 耗时占整个写入路径耗时的比例是很高的 (I/O耗时与内存操作耗时是数量级的差别)
Q. 因此就看能否将这种 读 I/O 耗时从写入路径中消除掉呢?
A. 可以，但需要看场景. 如果是唯一索引，那么必须读上来，因为写入路径中必须先检查唯一性约束; 但是如果是非唯一索引，就没有必要检查唯一性约束了。
因此对于非唯一索引，可以考虑将写操作先放到某个写缓冲区内，等到有读操作的时候 (这时必须要读取 page) 再将写缓冲内的操作合并应用到该页面上.
PS: 这其实有点类似于 LSM 的思想了，即 append-only + "background" merge.
当然这个优化其作用有个条件，就是: 某个非唯一索引的 page 不在内存 buffer pool 中而需要先从磁盘上读上来; 否则效果不明显.
另一方面，优化的效果也在于对于多次同一个页面的写操作可以减少多次写磁盘的操作;
而且 二级索引的操作往往访问地址的随机性(分散度)强，也就是说 100次写操作会涉及到很多页面，这样利用写缓冲 IBUF，可以将写入操作都聚集到 IBUF tree 的少量页面内，从而减少 写I/O 的消耗;
(早期 只有 INSERT 被做写缓冲，因此叫 IBUF (insert buffer)，后来增加写入操作类型后，改名为 change buffer，但代码里还叫 IBUF)
TRX_SYS: 回滚段头部地址数组 --> 回滚段 --> undo段 --> undo log --> undo records

##### .ibd file (file-per-table tablespace)
![Single-table Tablespace Overview](./ib__fsp__pics/IBD%20File%20Overview.png)\
![IBD File Overview](https://github.com/user-attachments/assets/792fb20c-c203-4747-b229-f99601c48e31)

>.
FILE: t.ibd
0: FSP_PAGE | XDES_PAGE
1: IBUF_BITMAP_PAGE
2: FIRST_INODE_PAGE (nonleaf segment (1st) + leaf segment (2nd))
3: FIRST_INDEX_ROOT_PAGE (in nonleaf segment)
... ...

. 两个表空间的0号、1号页面分别类型都是 FSP_HDR/XDES page, IBUF_BITMAP page


################################################################
# #### Details of A Tablespace
################################################################

这里先回推导一下空间管理所需的信息和基本数据结构，然后进一步去看 InnoDB tablespace 附加的结构: Extent & Segment.

################################################################
## #### Basics: 双向链表结构
***前提条件: 在|`同一个表空间中`|涉及的双向链表的结构.***

```
  因此 space_id 都是统一的，涉及表空间内的地址，都可以仅用 <page_no,offset> 的组合来表示，而省去 space_id;
```

### 一个简单的模型: tablespace = [pages ...]
```
Q. 一个虚拟的场景: 假设只有 FSP & pages 这两个粒度的存储结构，那么应该如何进行空间管理呢?
A. 首先，一个page至少有2种状态: {free, used}. 因此就可以将整个表空间划分成2类 pages 的集合: free_list & used_list.
这里引出2个问题:
1. 链表结构是怎样的? 如何存储?
2. 考虑状态信息的汇总，还会需要什么数据结构?
```

#### 双向链表数据结构

![Doubly-linked List Base Node](./ib__fsp__pics/List%20Base%20Nodes.png)\
![List Base Nodes](https://github.com/user-attachments/assets/683d8153-135b-4311-aedb-b066819fda07)

![Doubly-linked List Node](./ib__fsp__pics/List%20Nodes.png)\
![List Nodes](https://github.com/user-attachments/assets/f49bab64-05c3-46a5-89a0-5d48dbab086f)

```
* fil_address: {page_no(4), byte_offset(2)}, 6 Bytes.
  byte_offset: 2Bytes.
    page_size: generally as 16KB, can be changed to be at most 64KB at compile time. 64KB -- 2Bytes.
  page_no: 4Bytes ==> 2^32 = 4 * ((2^10)^3) > 4 * (1000^3) = 4 Billion (40亿)
  space_id: 4Bytes > 40亿个. (假设最2高位用作标记，那么至少也有 10亿个余量的表空间，一般来说足够用).
* list_base_node: 链表表头 (自己本身并不被视为做一个结点，一般存放在)，代表整个链表.
  {count(4), first_addr(6), last_addr(6)}
  链表
* list_node: 双向指针 -- {prev_addr(6), next_addr(6)}: prev/next as fil_address.
  链表上的结点结构包含 list_node 即可.
```

* 使用方法:
  * 每个需要双向链表的 数据结构，在其空间内腾出12字节给 list_node 结构;
  * 链表表头存储在某个特殊 page 的数据区域 或者 作为单独的某类 header 存在于 page 中;

e.g. 比如具体到上面的基于 page 的双向链表的例子:
(1) 结点: page 内专门设置在头部的部分 提供 12 Bytes 空间存放 list_node，以便将该 page 置于 free_list 或者 used_list 中 (两者选其一且互斥);
(2) 表头: FSP header page (0号页面) 头部存储 2个链表表头，每个各 16Bytes: free_list_base_ndoe, used_list_base_node;

* 注意，这和我们一般在内存中实现的链表数据结构是不同的设计;
```
// 常规内存中实现的链表结构: object/data 指针与 prev/next 指针是平级的.
struct _node_t { struct _node_t* prev; struct _node_t* next; void* object; };
// 而上述链表结构是将 双向结点指针 prev/next 内嵌于 object 所属类型结构的里面;
// 这种内存数据结构的设计在 Linux kernel / DBMS kernel 中都出现过;
// ////////////////////////////////
// Q. 好处? 设计? 也许我们可以留到后面的其它话题中再统一提及并做对比.
// ////////////////////////////////
```

#### 位图结构与分组结构

**位图**
如果我们希望看到一大批页面的全貌 (比如做一些统计)，那么有2种方式:
方式1. 将页面的 free_or_used 的状态信息存储在每个页面头部，这样就需要遍历所有的页面来支持统计操作;\
![state in header](./ib__fsp__pics/page__header__state.jpg)\
![page__header__state](https://github.com/user-attachments/assets/150b6536-64d4-43ed-a9fe-d351beaf077d)

方式2. 将若干连续页面组成一组，这一组的页面的状态信息汇总到一个数据结构中，形成一个位图;\
![state bitmap](./ib__fsp__pics/page__bitmap__states.jpg)\
![page__bitmap__states](https://github.com/user-attachments/assets/281c0259-db7b-4e79-97c7-30ac824c5d5c)

汇总信息的方式，虽然本质上也是 O(N) 时间复杂度的操作，但是由于所需的空间更小，其所涉及的 I/O 操作会**成倍**减少，从而大大缩短统计操作的耗时;
另一方面，就算需要访问随机的一些页面的状态信息。如果访问页面地址的随机性不是太大 (比如一个分组内会访问几次)，那么只需要访问相对较少的页面就可以支持这些操作;


**分组**

如果我们采用方式2，那么将面临一个问题:
bitmap 虽然很大程度上聚集了一组连续页面的某类状态信息，但是本质上空间复杂度仍然是 O(N) (N: 页面数量)。这样当页面非常多的时候，最坏的情况是 bitmap 大小会达到或超过 单个页面大小。这就面临要**将 bitmap 进行跨页存储、分割**的问题了!

于是方式2需要增加对页面的分组:\
![grouped bitmap of states](./ib__fsp__pics/page__grouped__bitmap.jpg)\
![page__grouped__bitmap](https://github.com/user-attachments/assets/ed1a6e30-08c4-4038-94aa-1ce5bc778771)

这样就可以解决 bitmap 无限增长的问题了.

Note: 以 FSP: [pages] 这种最简单的方式建立一个讨论问题的模型.

### **Summary**
**链表**: 内嵌在用户数据结构中的 list_base_node & list_node;
**位图**: 汇总状态信息 或者 管理连续页面 ==> 本质上是一个数据结构，类似于 管理一组页面的一个描述符;
**分组**: 描述符或者位图结构空间复杂度是 O(N)，页面多会导致无法存放单页面内，因此需要进行分组管理;

################################################################
## #### Extent & Segment Details
################################################################

### Extent
**区是一组连续的固定大小页面的集合.**
**表空间可以看成是区的序列/数组 (增加了一级的容器)**
在 page 上加上一层 extent，所有的页面的分配都要经过 extent 这一层;
在空间管理方面，无论是 FSP 还是 FSEG 都是直接管理 extent，即使是 FSEG 所使用的 frag-pages 也是从 FSP's free_frag_extent 中分配而来的;

FSP 中使用3个链表对 extent 进行管理，链表表头存放在 FSP header 中;

![FSP Overview](./ib__fsp__pics/Space%20File%20Overview.png)\
![Space File Overview](https://github.com/user-attachments/assets/d195eddb-c0a5-48c1-ae00-8de5957d8000)

![FSP_HDR: 3 extent lists](./ib__fsp__pics/FSP_Header__extent_lists.jpg)\
![FSP_Header__extent_lists](https://github.com/user-attachments/assets/5871b629-465c-42fd-8851-dcbd311291ce)

![FSP_HDR/XDES Overview](./ib__fsp__pics/FSP_HDR%20Page%20Overview.png)\
![FSP_HDR Page Overview](https://github.com/user-attachments/assets/2b82bc53-11c5-4519-914f-5b2347f02879)

![XDES Entry](./ib__fsp__pics/XDES%20Entry.png)\
![FSP_HDR Page Overview](https://github.com/user-attachments/assets/62e42af4-7c32-4d16-8540-bd61cc80db6e)

* **基本模型**
```
fsp == [groups:[extents:[pages ...], ...]].
fsp_1st_page == fsp_header_page ----> fsp_header ----> fsp-space-management: 3 extent lists: {free_list, free_frag_list, full_frag_list}.
group_1st_page == xdes_header_page ----> [xdes_headers:{bitmap:[page-state(s):free|clean ...]} ...].
```

* **位图与分组**

PS: 以下关于 **位图与分组** 的阐述，可以参考上面关于 space-pages 这个简单模型的讨论.

```
Q. 为什么需要位图? (bitmap_size = 64pages * 2bits/page = 16Bytes)
A. 首先，要管理每个 extent，需要一个描述符 XDES;
其次，每个 extent 所包含的连续的 pages 需要一个空间管理机制，这个机制就是用 bitmap 实现;
再次，为什么可以用bitmap来实现呢? 因为它们是连续的，与bitmap之间有一一对应关系;
最后，如果不用 bitmap 呢?
那么就需要用诸如链表类的结构将其串联起来，链表表头存放在 XDES 结构中。但是这样就无法对 extent 进行页面使用情况的统计了。
```

一个小需求: 统计 used_list 在整个表空间内的分布，可以以直方图为结果 (横轴是 某个 page_no 范围，纵轴是该范围内的)

```
Q. 为什么需要有大分组? (group = 16384 pages = 256 extents)
A. 因为需要单独的 extent descriptor (XDES) 结构来表达 extent 的状态和其下所有 page 的状态信息的汇总;
这样显然不可能将所有 XDES 都放在一个 page 中(数据区域);

将大分组的一些信息聚集、汇总到其首个页面中，这样便于统计 (只需要读取1个page，而非去每个 page 中去进行查看);

VS. 单纯的 FSP: [pages] (没有 extent 概念)的结构下，需要分组的原因是:

Q. 为什么不把 XDES 直接放在一个 extent 之中的首个页面中呢?
A. 个人想法是效率问题，就是 那样的话如何对一大批 extents 进行管理呢? 就又回到 上面 space-pages 模型中去了。这样，基于有对 extents 进行汇总的需求，还是会需要将若干连续 extent 分成一组并将它们的 XDES 放在该分组页首。即 汇总(聚集) + 分组.
```

* **XDES.state**

**`XDES.state`**: { `XDES_FREE` | `XDES_FREE_FRAG` | `XDES_FULL_FRAG` | `XDES_FSEG` }
>.
第一种是 属于 FSP.free_list;
中间2种是属于 FSP 下面的 extent，不属于任何 FSEG;  // XDES.fsegID = 0.
最后一种是 extent 属于 (已分配给) 某个 FSEG;  // XDES.fsegID > 0.

* **工具性功能**
>.
根据 space_id, page_no 定位到某个页面属于哪个 extent. (紧密排列方式提供隐含的地址信息 <== 数组).
@@ xdes_t* xdes_get_descriptor(ulint space_id, ulint offset, const page_size_t& page_size, mtr_t* mtr).
@@ ulint xdes_calc_descriptor_page(const page_size_t& page_size,ulint offset).
也能得到对应 extent 所属的分组 group ==> 从而可以得到 XDES page for the group.
==> 拿到 XDES entry ==> 该 extent 本身的信息、状态、下辖的所有 page 的状态 (free与否).

* **分配与回收简述**
>.
需求场景: 从表空间中申请一个空闲页 (更上层需求可能来自很多地方)
==> 尝试找未满的 free_frag_extent (属于表空间) -- yes --> Got a free page!
NO! no free_frag_extent.
==> 尝试找 表空间中的 free_extent -- yes --> move it to FSP.free_frag_list.
NO! no free_extent.
==> 扩展表空间 -- yes --> Got free extent(s)!
NO! 磁盘空间不够!!!

>.
回收过程是逆序操作的.

################################################################

### Segment (FSEG)

#### FSEG Basics
**逻辑上的资源管理单元**

>. Q. 段怎么管理它所需要的空间呢 (page/extent)?
A. 首先，主要以区为单位进行管理，类似 FSP 管理 extents 一样，还是3个链表
其次，还有32个碎片页的位置 (逻辑指针)，见下;
\
Q. 管理信息存放在哪里呢?
A. 这就需要 段描述符 -- inode，见下.

描述符: **fseg-inode**
>. **FSEG-INODE**
**FSEG_ID**: 0 表示 未使用; >0 表示一个已分配的段;
**Extent Management**: 3-lists of extents in this segment: {free_list, not_full_list, full_list} + N_NOT_FULL_PAGES (length(not_full_list))
**Fragment Pages Array**: frag_pages[32], 每个段最多使用32个碎片页。
如果一开始只是需要很少量的页面的话，就先从 FSP 中分配单独的页面给 FSEG 使用; 如果需要的多，或者当前FSEG 页面用量超过一定限度，就开始从 FSP 中拿 extent 然后再从自己管理的 not-full extent 中拿 free page;

>. Q. fseg-inode 存放在哪里呢?
A. 表空间中有专门的 inode-page(s)，这类页面不属于任何段，而是直接隶属于其所在的表空间;
因此 inode-page 的分配是由 FSP 来分配的;
注，这也类似于有点分组的意思，只是灵活了许多，是按需动态分配 inode-page 以及 inode (slot);
\
Q. inode-page 如何管理?
A. 由表空间来进行管理，由于是页面(最底层容器)而非区(区还包含页)，因此只需要2个链表 free_inode_list + full_inode_list.

>.
**段头 (fseg_header)**: 存储 inode 地址 <space_id(4), page_no(4), offset(2)>. 10Bytes.

>.
Q. fil_address <page_no, offset> 这种结构并不包含 space_id，但是 fseg_header 为什么要包含呢?
A. ??? TODO.
@ 2024.10.xx
暂时没有找到需要跨越表空间的例子.

**基本模型**
```
fsp_header ----> fseg-inode-management: 2 inode_page lists: {free_inode_list, full_inode_list}.
inode-page: [inode, ...]
fseg_header ----> inode-page: {fseg-inode ----> fseg-space-management: 3 extent lists: {free_list, not_full_list, full_list}
```

![FSP_HDR: 3 extent lists](./ib__fsp__pics/FSP_Header__inode_page_lists.jpg)\
![FSP_Header__inode_page_lists](https://github.com/user-attachments/assets/969de336-0507-4d0a-ad2e-3a85a4e7e817)

![FSEG Header](./ib__fsp__pics/FSEG%20Header.png)\
![FSEG Header](https://github.com/user-attachments/assets/aa60282f-e7ae-48c2-a7ee-4ccb45d40406)

![INODE Page Overview](./ib__fsp__pics/INODE%20Page%20Overview.png)\
![INODE Page Overview](https://github.com/user-attachments/assets/5d4a3482-f980-44d6-9541-f5d45119fe5a)

![INODE Entry](./ib__fsp__pics/INODE%20Entry.png)\
![INODE Entry](https://github.com/user-attachments/assets/ed1d2f42-90fb-4678-8145-c53a5c3833c6)


>.
Q. 如何识别一个 inode 是否空闲?
A. inode.FSEG_ID == 0: true for free; false (>0) for in-use.

>.
Q. 如何识别一个 inode-page 是否有可用的 inode?
A. 里面没有维护位图之类的结构，所以就只能遍历里面的 inodes;

#### FSEG Creation

* 大致流程:
```
Given a `fseg_header` pointer, space_id:
. allocate a new NEW_FSEG_ID from FSP.FSEG_ID field (auto_incremental).
. allocate/find an free inode from a free (i.e. not-null) inode page (FSP.free_inode_list);
  <== allocate free page as a new inode page from FSP.free_frag_list
      IF FSP.free_inode_list is emty;
    <== allocate a free extent to FSP.free_frag_list from FSP.free_list
      IF FSP.free_frag_list is empty;
. set inode's fields:
  inode.FSEG_ID := NEW_FSEG_ID;
  init inode.3-extent-lists;
. fseg_header.address := &inode;
```

* 资源分配链条:
```
A free inode <---- inode_page (not-full) <---- free page;
free page <---- free_frag_extent (not-full) <---- FSP.free_frag_list;
FSP.free_frag_list <---- free extent <---- FSP.free_list;
```

#### Other Operations (TODO next-time)

################################################################

### FSP/FSEG-lists -- movable matrix

#### Lists in FSP.
```
----------------------------------------------------------------
FSP.free_list <----> FSP.free_frag_list <----> FSP.full_frag_list
    |  A
    |  |
    |  +--------------------+
    V                       |
FSEG.free_list ----> FSEG.not_full_list <----> FSEG.full_list
----------------------------------------------------------------
----------------------------------------------------------------
FSP.free_frag_list (extent)
    *
    |
    |
    |
    V
free_frag_extent (of [pages ...])
    |    A
    |    |
    |    |
    V    |
FSP.free_inode_list (page) <----> FSP.full_inode_list (page)
----------------------------------------------------------------
```

#### Extent_Lists/Frag_Pages-Transfer-Matrix
. extent-size >= 2 pages
0: impossible.
1: allocated.
2: freed.
3: frag-list <--> frag_page

```
+----------------------+---------------+--------------------+--------------------+----------------+--------------------+----------------+----------------------+
| TO-LIST              | FSP.free_list | FSP.free_frag_list | FSP.full_frag_list | FSEG.free_list | FSEG.not_full_list | FSEG.full_list | FSEG.frag_page_array |
+======================+===============+====================+====================+================+====================+================+======================+
| MOVED-FROM           |               |                    |                    |                |                    |                |                      |
+----------------------+---------------+--------------------+--------------------+----------------+--------------------+----------------+----------------------+
| FSP.free_list        | 0             | 1                  | 0                  | 1              | 0                  | 0              | 0                    |
+----------------------+---------------+--------------------+--------------------+----------------+--------------------+----------------+----------------------+
| FSP.free_frag_list   | 2             | 0                  | 1                  | 0              | 0                  | 0              | 3                    |
+----------------------+---------------+--------------------+--------------------+----------------+--------------------+----------------+----------------------+
| FSP.full_frag_list   | 0             | 2                  | 0                  | 0              | 0                  | 0              | 3                    |
+----------------------+---------------+--------------------+--------------------+----------------+--------------------+----------------+----------------------+
| FSEG.free_list       | 2?            | 0                  | 0                  | 0              | 1                  | 0              | 0                    |
+----------------------+---------------+--------------------+--------------------+----------------+--------------------+----------------+----------------------+
| FSEG.not_full_list   | 2             | 0                  | 0                  | 0              | 0                  | 1              | 0                    |
+----------------------+---------------+--------------------+--------------------+----------------+--------------------+----------------+----------------------+
| FSEG.full_list       | 0             | 0                  | 0                  | 0              | 2                  | 0              | 0                    |
+----------------------+---------------+--------------------+--------------------+----------------+--------------------+----------------+----------------------+
| FSEG.frag_page_array | 0             | 3                  | 3                  | 0              | 0                  | 0              | 0                    |
+----------------------+---------------+--------------------+--------------------+----------------+--------------------+----------------+----------------------+
```


################################################################
## #### 表空间级别操作的一致性保证
################################################################
这里只做非常简单的描述，因为涉及的 `mini-transaction` 需要单独起一个topic.

>.
**Q. 如何进行FSP内部操作的一致性保证?**
A. **Buffer Pool** + **mini-transaction** (本文中暂时简称 mtr: 这也是 InnoDB 中的类型名称 (mtr_t))
**核心是: 记录 redo log (for recovery) + 内存中 page 操作的并发控制 (mini-transaction)**
需知晓 `mini-transaction` 有如下重要特性:
. 与事务有关，但又不一定被包含在事务内运行; why?
  因为 mtr 是保证物理结构的操作的一致性的，并不涉及非逻辑操作 (逻辑操作的一致性由事务(transaction)来保证)
. 只能提交，不可回滚;
. 只涉及两类资源: 锁资源 (page-level latch)、日志 (redo log)，不涉及 undo log;
. 一般来说，加锁可以保证2个mtr操作同一个page时能够做并发控制;
. Recovery 时第一步扫描就是 REDO-LOG-pass，这些日志全部是在 mtr 范围内(mtr_commit)记录的;
. 是否会死锁等问题需要由 mtr 的使用者(程序员)来考虑;

这个也许是涉及 InnoDB物理层 多个核心模块的综合性的问题，以后可能会更新于 `innodb file system`:`fil0fil` 模块 & `innodb buffer pool`:`buf` 模块 & `mini-transaction`: mtr 模块 & `innodb redo log`:`log` 模块，先留着吧~

>. **这里举一个简单的例子说明一下:**
example: 假设要操作表空间中的链表结构，双向链表表头存放了2类元素: first&last-node-addr + count.
如果现在要插入一个元素，那么需要更新的是2个内容:
1\. 链表结构要插入或删除相应的元素;
2\. count;
实际上，count 本质上只是一个要返回链表元素个数的快速路径，没有这个字段也不影响正确性，因为扫描一遍链表就可以知道 元素个数. 只不过 那样效率太低了 O(N)，现在增加一个字段 count，使其操作复杂度降为 O(1)，代价就是 **增加了冗余信息 并且需要 在更新链表结构的同时也要维护这个冗余信息**.
这个冗余信息的维护就带来了一致性的问题:
(1) 并发控制: 链表和count 两个信息的更新必须是原子的，其它线程不能打断这个更新;
(2) 可恢复性: 需要记录日志，保证恢复时，不仅恢复 链表结构 也要恢复对应的 count 字段值;

>.
Q. transaction VS. mini-transaction?
A. 逻辑操作 -- TRX: [mtr, ...] VS. 物理操作 [mtr, ...]
后面讲事务相关的内容时会讨论~


################################################################
# #### Typical Examples
################################################################

################################################################
## @ 2024.09.22 提出的问题
################################################################

>.
Q. 一个段 (FSEG) 在一开始使用了碎片页，在之后如果对于free page需求增多而需要开始申请 extent (更大的分配单位)，那么之前已分配的碎片页是否会"移动"到 extent 中?
A. **NO!**
我们模拟一下从建表时创建.ibd文件并初始化之后的情形，假设该表没有任何二级索引，只有一个聚簇索引.
一开始 .ibd 文件大小为 96KB ( = 16KB/page * 6 pages)，其中已经使用的 pages 数量是4个.
随着数据的插入 (only by INSERT)，page_no=3 的聚簇索引树的根结点需要分裂，此时至少需要添加2个pages (nodes)，这2个结点作为 root page 的子结点.
注意，这里 root page_no 是不会变化的. (涉及到一些元信息的改动，比如 SYS_INDEXES.PAGE_NO 字段以及由该字段赋值的一些内存结构的成员变量 等)
这样就正好使用完了一开始给 .ibd 分配的 6 pages.
\
当3个结点的 B+-tree 再次发生页分裂时，需要在 leaf-page-segment 内申请至少1个结点 (page)，但是目前该 segment 使用的都是 fragment pages.
经过条件判断应当得到，需要先将表空间一点一点扩展到所需要的 free page from the 1st frag extent in FSP.
(从 96KB 一点点扩展，直到扩展到 64 pages = 1MB -- 1 extent，但是一般来说扩展到 32多一点 frag pages 之后就开始直接分配 extent 了)，然后就开始以 extent 为单位进行扩展和空间分配.
注，对于扩展到 32个多一点点 frag pages (< 1MB) 之后开始以 1MB (1 extent) 为单位进行扩展时，InnoDB 会先将 .ibd 文件扩展到 1MB (大概从 0.5MB多一点点 直接扩展到 1MB，后面近0.5MB暂时为 free pages)，然后再以 extent size 为单位进行扩展.
这个过程中是没有任何所谓 碎片页移动到 FSEG's extent 的动作的，即 已经分配并由FSEG使用的 fragment pages 内容是不会被因表空间层面的操作而移动的. (后面可能部分数据会因 B+-tree 结点分裂而发生移动，但是这不是整个 page 的移动)
\
>>For only 1 segment:
extend to page_no --> extend 0.5 extent when free extent required --> extend 1 extent after 1MB --> extend 4 extents after 32MB
Initial:         |----|
TO some page_no: |--------|
TO ~0.5MB:       |--------....----|
TO 1MB:          |--------....................----| (AS one |--..extent..--|)
2MB,+1MB:        |--..extent..--| + |--..new extent..--|
< 32MB,+1MB:     |--..extent..--|...|--..extent..--| + |--..new extent..--|
\>=32MB,+4MB:    |--..extent..--|...|--..extent..--| + |--..new extent..--|\*4


>.
Q. 系统表空间 (ibdata1) 中各种特殊系统页是否被包含在其内 FSEG_HDR 所指向的 FSEG 之中呢?
A. **YES!**

**系统表空间内若干特殊系统页的处理机制**
>.
**`@@ fsp_header_init() for space-0.`**
负责初始化 **page-0, page-1**
```
初始化 FSP 或者 分配 free extent 时，会更新(填充) FSP.free_list (因为有新的 extent 加入进来了)
+-- @@ fsp_fill_free_list
    在 buffer pool 创建页面: 一个group的0号(XDES array)、1号(IBUF bitmap)页面;
    并且在该 group 0号页面设置对应的 XDES.bitmap[0/1].free_bit := FALSE, 表明头2个页面已经已使用.
具体到 FSP header 部分，就是整个 FSP 的0、1号页面被标记为已使用.
END
```

>.
**`@@ fseg_create[_general](space, page, ..., byte_offset /* inode offset in page */)`**
负责创建段以及初始使用的其它页面 **page-2 (1st-inode-page), page-N (fseg header page)**
***`参数 page==0 时 负责在段内分配(第)一个页面来存放 fseg header (inode addr: 10 Bytes);`***
***`参数 page!=0 时 在给定的地址处 <space_id=space, page_no=page, byte_offset> 存放 fseg header 信息;`***

```
创建一个 inode (fsp_alloc_seg_inode);
填充该 inode 信息;
***IF param:page == 0***  // 动态从 fseg 中分配 fseg header page.
  // 该分支主要被 创建系统页面 的过程所使用.
  在该段中创建 fseg header page: that contains the fseg header (10 Bytes) (fseg_alloc_free_page);
  填充 fseg header: <inode_space_id, inode_page_no, inode_offset>;
  其中, inode_offset 是输入参数，也就是说，这种情况下 fseg header page 是动态分配的，但是 page 内部存放 fseg header 的位置是由上层使用者指定的.
***ELSE  // param:page != 0.***  // 指定已有的一个页面为 fseg header page.
  // 该分支主要被 索引树根页面 的过程所使用.
  由该参数指定的三元组 <space_id, page_no, byte_offset> 来表示 fseg header 的起始地址是这里，是已有的一个页面.
END
```

这(param:page=0)就足以证明: ***`一般来说，包含 fseg header 的系统页是被包含在该 FSEG 之中的，并且作为该 FSEG 之中第一个被分配出来的页面.`***

>. 举例说明
e.g. IBUF_HDR, TRX_SYS_HDR, DICT_HDR ...
e.g. UNDO_SEG_HDR (这个在高版本mysql中属于单独设定的若干 undo tablespaces，暂略)
\
PS: 下面的阐述将用到如下属于或者表达习惯:
`page_id格式: <space_id, page_no>.`
`fseg header: inode 地址 (<space_id, page_no, byte_offset> 10 Bytes)，一般是一个地址，对于 index fseg header 会包含 2个inode地址.`
\
**IBUF_HDR page: <0,3>**
创建 ibuf segment 时候存放 fseg header (i.e. inode address) 的页，也是该段的第一个页面
*IBUF_ROOT_PAGE: <0,4>*
从 ibuf segment 中分配出来的第二个页，作为 IBUF 对应 B+-tree 根结点页面.
其中并没有存放 ibuf fseg header，这与一般的表的索引 B+-tree 是不同的. (ibuf tree 并不属于任何表)
*对于一般B+-tree root page 中头部有存放 20 Bytes fseg-header-entry 的地方 (index fseg header)*
而在 IBUF_ROOT_PAGE 对应的 index fseg header 20个字节的区域存放的是其它内容:
`#define PAGE_BTR_IBUF_FREE_LIST	PAGE_BTR_SEG_LEAF`
`#define PAGE_BTR_IBUF_FREE_LIST_NODE PAGE_BTR_SEG_LEAF`
这里有20个字节的空间，只用到 12 或者 16个字节的空间来管理 ibuf tree pages，即 存放页面空闲链表.
ibuf root page: PAGE_BTR_IBUF_FREE_LIST (16B)
ibuf non-root page: PAGE_BTR_IBUF_FREE_LIST_NODE (12B)
\
**TRX_SYS_HDR: <0,5>**
@@ trx_sys_create_sys_pages
+-- block = fseg_create(TRX_SYS_SPACE, **0 /\*page_no=0*/**, TRX_SYS + TRX_SYS_FSEG_HEADER, mtr);
==> 参数 page_no=0 表明会将 fseg header 放在该"TRX_SYS SEGMENT"段内
\
**1st-RSEG_HEADER-page: <0,6>**
也是如此: 其中 rseg header 包含了 10个字节的 rseg FSEG header 字段.
\
**DICT_HDR: <0,7>**
数据字典的段也是一样的，需要先创建 dict segment (inode)，同时将 inode 地址写入到 dict header page 中的对应位置 dict fseg header.


B+-tree root page --> leaf/nonleaf segment header --> inode --> root page.

################################################################
## Example: 系统表空间中的系统页的分配
################################################################

### .ibdata1 文件的初始页面
>.
Q. 一些固定的系统级页面的创建以及其对应的固定的 page_no 是如何形成的?
A. Summary:
InnoDB 初始化(不是指实例的启动而是 bootstrap (首次使用前的初始化/格式化))时，需要对系统表空间进行格式化，此期间 各类系统页也需要进行分配。这些系统页作为访问各个子系统的持久化状态的一个入口;
分配各类系统页的操作是分散在各个系统组件的模块内的，比如 dict_boot, trx
\
FILE: ibdata1
0: FSP_PAGE | XDES_PAGE
1: IBUF_BITMAP_PAGE
2: FIRST_INODE_PAGE
3: IBUF_HEADER_PAGE
4: IBUF_ROOT_PAGE
5: TRX_SYS_HDR_PAGE
6: FIRST_RSEG_PAGE
7: DICT_HDR_PAGE
... ...
\
**在初始化程序中的执行顺序以及执行过程 (基本是 hard-coded) 决定了这类系统页的 page_no.
任何一个表空间，只有 0,1 两个页是硬性指定 page_no && 每个大分组(16384 pages)内的头2个页面也是固定会被标记为已使用，其余的所有页 (包括 2号页inode page在内) 都是通过 FSP 页面分配机制来进行分配的.**

```
按照上面提出的问题里面的过程，在 InnoDB 实例初始化时，会依次调用如下接口:
PS: 不用关注具体函数，只看文字说明即可!
fsp_header_init: 初始化表空间头部.
  ** 初始化0号、1号页面，为内定的特殊的已使用页面;
+-- btr_create (FOR IBUF B+-tree):
  创建 IBUF tree 所使用的段 (仅用1个fseg)，此时还没有任何段存在，也就没有 inode page 的存在 (FSP.inode_[free|full]_list 2个链表都是空的)
    创建段的过程中会分配 inode
      要分配 inode 就需要找到一个 free inode page，但现在没有任何 inode page，就会向 FSP 申请一个 free page 作为 free inode page 塞到 FSP.inode_free_list 中;
      ** 这样 2号页就被分配并使用了, i.e. page_no=2: 1st-inode-page for FSP.
    分配完 inode 之后，就会在该 fseg 内分配 段内的第一个页面，作为存放 fseg header (inode 地址) 的页面
      ** 这样 3号页就被分配并使用了, i.e. page_no=3: IBUF_HEADER_PAGE.
    最后，创建 IBUF tree 根结点，实现上是从 IBUF fseg 段内分配一个空闲页出来
      由于当前段内页面较少，因此还是以碎片页的方式从 FSP 中分配给 IBUF fseg.
      ** 这样 4号页就被分配并使用了, i.e. page_no=4: IBUF_ROOT_PAGE.
trx_sys_create_sys_pages: 创建事务系统相关的系统页面.
+-- trx_sysf_create(&mtr);
  创建事务系统段 TRX_SYS fseg
    该段的 inode 应该是从 1st-inode-page (page_no=2) 中分配的 free inode;
    在该段中创建事务系统头部页面 (TRX_SYS_HDR_PAGE)，然后将 fseg header 存放到该系统页中，由于段内页面较少，因此从 FSP 中分配碎片页;
    ** 这样 5号页就被分配并使用了, i.e. page_no=5: TRX_SYS_HDR_PAGE.(TRX_SYS_PAGE_NO=5).
  +-- page_no = trx_rseg_header_create(TRX_SYS_SPACE, univ_page_size,
					 ULINT_MAX, slot_no, mtr);
  创建第一个回滚段
    先从事务系统头部页面中分配一个 free rseg slot 出来 (肯定有,而且是第0个).
    该段的 inode 应该是从 1st-inode-page (page_no=2) 中分配的 free inode;
    在该段中创建 1st rseg header page 头部页面 (FIRST_RSEG_PAGE)，然后将 fseg header 存放到该系统页中，由于段内页面较少，因此从 FSP 中分配碎片页;
    将 1st rseg slot 填充信息: rseg header page <space_id, page_no>;
    ** 这样 6号页就被分配并使用了, i.e. page_no=6: FIRST_RSEG_PAGE.
dict_create:
+-- dict_hdr_create(&mtr);
  创建数据字典段 DICT_SYS fseg
    类似上面的系统页的分配过程，具体略;
    ** 这样 7号页就被分配并使用了, i.e. page_no=7: DICT_HDR_PAGE.
  后面是系统表的创建，这里就涉及到系统表的索引 B+-tree (及根结点)创建，root page's page_no 递增;
+-- dict_boot();

注意，每次分配完系统页面之后，都会有一个生产级断言来保证 初始化和系统页分配机制 能够分配出特定页号的各类系统级页面.
这些系统页面所属于和使用的段，其 inode(s) 都是来自于 1st-inode-page (容量是192个inode).
```

### .ibd 文件的初始页面
>.
Q. .ibd 文件中的4个页面的创建过程?
A. 具体如下:
0: builtin FSP HEADER page & XDES page.
1: builtin IBUF BITMAP page.
2: 1st inode page, for creating 1st inode of the non-leaf segment.
3: root page of 1st index, belonging to the non-leaf segment.
(both non-leaf segment and leaf segment will be created during @@ btr_create)
\
前3个页面的内定设置(page-0,1)与分配(page-2: 1st-inode-page) 都与系统表空间相同;
第4个页面的分配过程与 IBUF 有一点类似，但是不完全相同:

```
+-- fsp_header_init
  ** 内定设置 0号页、1号页 被使用.
+-- btr_create (FOR IBUF B+-tree):
PS: 详细过程可参考下面的 ".ibd 文件中的 B+-tree 页面创建过程" 问题.

  创建 Index B+-tree 所使用的2段，此时还没有任何段存在，也就没有 inode page 的存在 (FSP.inode_[free|full]_list 2个链表都是空的)
    先分配 inode page，再从 inode page 中分配 inode(s);
    ** 这样 2号页就被分配并使用了, i.e. page_no=2: 1st-INODE_PAGE.
    为首个索引树分配根结点;
    ** 这样 3号页就被分配并使用了, i.e. page_no=3: 1st-INDEX_ROOT_PAGE.
      i.e. clustered-index root page.
PS: 对于包含二级索引的表，还需要继续二级索引的创建过程。这样就会使用到 page-5,... .
```

################################################################
## Example: B+-tree使用的段的分配
################################################################
>.
Q. .ibd 文件中的 B+-tree 页面创建过程
A. 简单来说:
(1) 创建一个非叶结点的段，从 inode-page 中分配一个 inode;
PS: 具体分配的页面是来自于碎片页还是来自于段内的某个未满的extent，取决于当前表空间、段内空间的使用情况.
(2) 并在该段内分配一个页作为 B+-tree 根结点;
将该 非叶结点的段 的 inode 地址存入到 根结点页面的 PAGE_HEADER + PAGE_BTR_SEG_TOP 位置;
(3) 创建一个叶子结点的段，从 inode-page 中分配一个 inode;
将该 非叶结点的段 的 inode 地址存入到 (刚才已分配的根结点页面) 根结点页面的 PAGE_HEADER + PAGE_BTR_SEG_LEAF 位置;
\
PS:
. 1棵B+-tree占用2个段(inode)，而 inode-page 包含 192 个inode，一般来说一个表中的索引数量远远少于 192/2 = 64 个 (一般也就个位数)，因此创建段所分配的 inode 大概率都在 1st-inode-page.
. 表中的一个索引被创建时，会使用2个inode(2个段) + 1个root page (in NONLEAF fseg).


>.
Q. BLOB page 属于哪个段呢?
A. **B+-tree leaf-segment.**
@@ btr_store_big_rec_extern_fields
    //// 分配 BLOB page.
+-- block = btr_page_alloc(index, hint_page_no, FSP_NO_DIR, 0, alloc_mtr, &mtr);
    +-- btr_page_alloc_low(... level=0 ...)
            //// OK: IF level == 0 ==> PAGE_BTR_SEG_LEAF
            ////     ELSE          ==> PAGE_BTR_SEG_TOP (for non-leaf)
        +-- ...
\
想一想的话，这看着也是合理的，因为 leaf pages 存放的都是用户数据，而 blob pages 存放的是 leaf page record 中需要转储到溢出页的变长字段的 local-len 以外的部分，当然也属于用户数据相关的.


################################################################
# 参考资料:
https://blog.jcole.us/2013/01/04/page-management-in-innodb-space-files/
\
https://blog.jcole.us/innodb/
\
http://mysql.taobao.org/monthly/2016/02/01/
\
https://www.leviathan.vip/2019/04/18/InnoDB%E7%9A%84%E6%96%87%E4%BB%B6%E7%BB%84%E7%BB%87%E7%BB%93%E6%9E%84/
\
https://www.jianshu.com/p/55d861c59bc3
\
"Transaction Concepts and Techniques" by Jim Gray
