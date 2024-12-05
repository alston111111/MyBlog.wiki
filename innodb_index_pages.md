**B+-tree index pages**

TO-BE-CONTINUED

[video -- Index Page Brief Introduction](https://www.bilibili.com/video/BV1JDiXYjEgd/)

```
*** index page
  fil header
  [index header]
  infimum record, supremum record
  [user records]
  [free space]
  [page directory]
  fil trailer


*** space management
user records: singly-linked-list, with fragmented free bytes.
free space: PAGE_FREE (offset) points to the first byte of the free area.
garbage list: free-record-list, of physically deleted record(s) for reuse.
page reorganization: compact user records.

*** record management
structure & access path:
  user-records-list: logically ordered by record-key (either <clust-key> OR <sec-key, clust-key>)
  page directory: index structure for binary search, as an array of dir-slots
    each slot contains a sub-list of contiguous records, last one is the owner of the slot;
    each slot is represented by the origin-offset of the slot owner record in the page;
    stored in reverse order, from the byte before the start of FIL_TRAILER.
      why in reverse order?

about heap_no counter:
  related to record lock module
  record's heap_no maps the record to the index (position) in the lock-struct's bitmap, in which
    each bit indicate if the corresponding record is locked by this lock-struct.

optimization for insert operation:
  PAGE_INSERT_DIRECTION (LEFT/RIGHT/NONE), PAGE_N_INSERTIONS(how many successive inserts), PAGE_LAST_INSERT(offset).
  find the insert position pointed by PAGE_LAST_INSERT in O(1) time.

other index header fields: (TODO, more details)
```
