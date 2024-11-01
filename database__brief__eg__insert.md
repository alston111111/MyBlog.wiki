```
################################################################

PS: 英文的注释是因为看代码的时候没有中文，顺手就记录下来了。
中文是为了怕自己后面再来看的时候，万一断片儿看不懂咋办，哈哈哈~
这仅仅是我的乱七八糟的习惯~

################################################################
#### Brief Summary of the Execution of DML(s) in InnoDB
################################################################

Q. How to execute DML in InnoDB?
A. These are the High-level Steps In InnoDB:
(1) METADATA: open the table(s): read table metadata from data dictionary;
(2) execute DML (write);
(2.1) DATA: build the index entries for the table;
(2.2) LOCK: lock the table intentionally in InnoDB;
(2.3) DATA: allocate auto-increment ID / ROWID;
(2.4) LOCK: lock the physical record or the gap around the target position;
(2.5) LOG: take undo logging about the row operation;
(2.6) LOG & WRITE: take redo logging AND operate on the index B+-tree;
(2.7) IO: flush the dirty pages to disk asynchronously (only) after the owning transaction is committed;
(-) END

以上大概是这样的流程，与下面的稍微详细一点的流程的标号不见得对得上，因为上面的总结涉及了加锁和记录日志的操作，而下面的过程主要涉及数据层面的写入过程而不包含加锁和记录日志.

################################################################


################################################################
#### For example, INSERT statement
################################################################
我们暂时先以 simple-INSERT 语句为例，暂时不涉及:
(1) UPDATE 语句，会涉及到更加复杂的情况，为简化，暂时不做赘述;
(2) 更加复杂的 `INSERT INTO ... ON DUPLICATE KEY UPDATE` (可能会转化为类似 UPDATE 的情形) / `REPLACE INTO` 场景;

注意，下面所有描述的语境全部是在 InnoDB 层的，暂时不涉及SQL层

////////////////////////////////////////////////////////////////
//// 1. Open the table.
////////////////////////////////////////////////////////////////
> load the table metadata in InnoDB from data dictionary on disk
# 从磁盘上的系统表空间中的数据字典表中加载 待访问的表的数据字典对象 到内存中，如果它(们)不在内存 dict-cache 中的话;

Before reading or writing data at InnoDB level, MySQL opens the table for the DML;
==> load into the dict-cache the dict_table_t object from `SYS_TABLES` etc. system tables on disk (stored in B+-tree(s));

如果已经存在或者加载完毕后，可以供后续过程需要时进行访问，来读取表、列、索引、字段等相关的元信息，以便完成正常的结构化数据的访问功能。
对于物理记录和逻辑记录而言，无论是 读(解码) 还是 写(编码) 都需要数据字典(表结构等信息)的支持;

> 数据字典表包含: SYS_TABLES, SYS_COLUMNS, SYS_INDEXES, SYS_FIELDS, SYS_TABLESPACES, SYS_DATAFILES, ...

////////////////////////////////////////////////////////////////
//// 2. Execute DML.
////////////////////////////////////////////////////////////////


////////////////////////////////
//// 2.1 Build index entries from MySQL Row Data.
////////////////////////////////
. create and build a logical tuple (index entry) for each index
# 根据MySQL行数据，为表中的每个索引构建一个 index entry (索引对应的逻辑记录);

Input: MySQL Row Format row data: uchar * mysql_rec

Build InnoDB-Formatted row with virtual columns
  create row tuple with virtual columns:
    just making the fields structure, and
    copying type info from table metadata;
      (type info: main & precise type, col-len, mbminmaxlen)
  set each field's data in tuple from mysql_rec
    Convert field's data from MySQL-Format to Innobase-Format;

Build the index entry list;
  foreach index of the table;
    Build the index entry as dtuple_t <== built from InnoDB-Formatted row;
  All the index entries about this table forms the entry list;

////////////////////////////////
//// 2.2 B+-tree INSERT for each index of the table.
////////////////////////////////
# 对每一个索引对应的B+-tree，将逻辑记录(在途中转化为物理记录)插入到该树(的叶结点)中;

. 1:1 mapping: entry -- index -- B+-tree;

Logical Operations:
for each index entry and its corresponding B+-tree:
  insert the entry into the B+-tree;
  ==> into some leaf node;

The Bridge between logical data structure and physical storage structure:
. `node === page`;
. segments in tablespaces;  // 这是我今天才加上的.
这是我的观察和理解，可以反驳和纠正!!!

////////////////////////////////
//// 2.3 B+-tree INSERT at physical level;
////////////////////////////////

Q. How to store the B+-tree for an index in the tablespace?
A. The B+-tree is stored in the tablespace which contains the table, with each node as one page in the tablespace.
Links: In B+-tree index page header, there are the prev/next pointers to neighboring records AND user records each as <key => node-pointer to child node/page>;
The page_no(s) are not consecutive;

表包含若干索引，每个索引对应一颗 B+-tree，B+-tree 的每一个结点对应一个表空间中的 page，因此 B+-tree 是以有一定分散程度的 pages 的形式 存放在表空间中;
B+-tree 数据结构的构成由每个结点对应page中的逻辑指针字段来实现，其中包含 同级左、右邻居的指针 以及 一组以用户记录形式存在的(如果是内结点) <key => 子结点指针>，子结点指针即子结点的 page_no;
B+-tree 所有结点对应的 page 并非具有连续的页号;

--------------------------------
* 3-layer architecture from tables to files:
. Table & its Indexes: B+-tree with nodes as pages;
. Tablespace: decouples the addressing of tables to files;
  A sequence of pages;
. Files in File System.

Addressing space mapping:
table ----> tablespace (space_id)
index ----> B+-tree (root_page_no) ----> each target page_no during searching process in the B+-tree.
access path is from the root down to a leaf page.

表空间可以将 (逻辑对象） 表与文件 (物理载体) 解耦，多出这一层 相当于将表视为存储在表空间里，而表空间则是存储在文件中的。
这种方式可以将表空间的实现封装起来，对上层而言只是知道 表空间 这个概念，而看不到其实现方式 (文件与文件系统);

--------------------------------
for each access to a page in the index B+-tree:
  <space_id, page_no> as page_id ==> where the page is located in the tablespace.
  tablespace (space_id) + page_no ---> which file & which offset in the file?

  load the page into Buffer Pool: page_id ==> memory address of the page frame (16KB) and its control block (metadata for the frame in memory).
  access the any content in the 16KB page: header, body (another level of header and body), trailer.
    index page: access physical records or search the target postion for the search-tuple(index-key);

<== access path: based on the data structure and its access method
  e.g. B+-tree: top-down search (based on binary search) + scan records / pages at the same level (based on the link-pointers `prev/next` to a page's neighbors).

当要将一个 index entry 插入到 B+-tree 中的时候，逻辑上是会走一条访问路径: 从根结点到叶结点;
实现上，当要读取/写入 访问路径上的结点(page)时，先将该 page 从磁盘的表空间中读取到内存 BufferPool 中，再直接从内存中访问该 page frame;
在某个page(内存)中通过二分查找找到 ins-key 所在的位置，这样就找到了需要继续访问的下级子结点 (page_id:<space_id, page_no>)，继续迭代就好了;
当找到叶子结点时 (leaf page)，仍然通过二分查找找到合适的 insert-position: 表现形式是一个已经存在物理记录 (cursor 所在)，ins-key (record) 要插入到 cursor 的后面 (next to the cursor);
修改改 leaf page 之后，就由 BufferPool 模块的刷盘子系统 (buf0flu: flush system) 来处理后续的 dirty page 落盘的事情;

Q. 访问的起点/源头从哪里来呢?
A. B+-tree root page's page_no 存储在数据字典中，在打开表并加载元数据时，就将这个信息加载到内存数据结构中了 (i.e. dict_index_t::<space,page_no>);
确切地说，是在这个系统表字段中: `SYS_INDEXES`.`PAGE_NO`.
至于说这个 root_page_no 是怎么得到的，这个涉及表空间模块的细节，留在后续在讨论吧。

--------------------------------
* Buffer Pool:
--------------------------------
. page image in memory;
. The only way to access a page in a tablespace on disk;

. 这是上层访问表空间页面的唯一途径;
无论要对一个磁盘上的page进行读还是写，都需要先将该page加载到内存BufferPool中，作为一个 page frame (16KB page image);
如果所需要访问的page已经在 BufferPool 中，那么就可以由上层 (逻辑层模块) 访问该 page;

. 在BufferPool中的 page frame 会有一种状态: dirty/clean;
被写过的page 会变脏，由flush子系统进行后台异步的脏页刷盘或者在紧急情况下由前台用户线程同步地完成脏页刷盘;
脏页被刷盘后会立即变为 clean 状态;
只有 clean 状态的 page 才能够被淘汰出 BufferPool; dirty page 要先被刷盘变为 clean 才可能被淘汰;

(i)  WRITE: write sth into the page, which would make the page dirty;
The page would be flushed to disk either asynchronously or synchronously, which would make it clean again;
(ii) READ: load the page from disk to Buffer Pool, and read the contents in the page;

################################################################

```