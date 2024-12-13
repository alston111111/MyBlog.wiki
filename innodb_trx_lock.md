TO-BE-CONTINUED

[video -- transaction locks](https://www.bilibili.com/video/BV1wkiXYQEdX/)

```
****** Abstraction
*** 3 layers:
Concurrency Control & Locking Theory.
Algorithms.
Design & Implementation.

*** Concurrency Control & Locking Theory
[Conflict Serializable & 2PL], [Recoverable,ACA & S2PL], [Strict & SS2PL]
Isolation Levels & Locking
Lock Granularity & Lock Graph & Lock Modes: {S,X,IS,IX,SIX,U}

*** Algorithms
ARIES-KVL: key-value locking for B+-tree index.

*** Design & Implementation
** Lock Manager
+-- Lock Table (containing all object lock structs, granted or waiting)
    +-- Lock Queue
+-- Lock Conflict & Conversion Table
    +-- Lock Types & Modes
    +-- logic of judging conflicts of two locks;
+-- Lock Struct
    +-- owner_trx
    +-- lock_key & hash_key
    +-- type_mode
+-- Lock Dependency/Waiting Graph & Deadlock Detector
    +-- trx->trx_locks
        +-- locks held by this trx;
        +-- the lock that this trx is waiting for; (pointing to another trx: the waiting-edge)
    +-- together with info from:
        +-- lock_struct->owner_trx;
        +-- lock_queue with the same lock_key;
```