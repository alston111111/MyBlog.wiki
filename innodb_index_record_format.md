[video -- series of InnoDB index record format (first video)](https://space.bilibili.com/3546765672319238/channel/seriesdetail?sid=4515382&ctype=0)

***

* **InnoDB Index Record Format -- general format, some perspectives**
```
** format framework (3 parts)

|-------------------------> header <-------------------------|--> data <--|
[field descriptor array(s) | extra bytes (record-level meta) | field data ]

header + data-dictionary ==> each field's offset and length ==> field's data.

** perspectives

old VS. new style
clustered VS. secondary index
leaf VS. non-leaf node (page)
inlined VS. externally stored field
```

![IMG_1529](https://github.com/user-attachments/assets/88b7dd4f-b9da-4db1-8cdc-1fd0858102d8)

* **clustered VS. secondary index records & leaf VS. non-leaf records**
![IMG_1530](https://github.com/user-attachments/assets/0fee3dcd-6c91-4478-87ba-d547d4ad3f3f)

* **old-style AND new-style record format**

**commons & diffs**
![IMG_1532](https://github.com/user-attachments/assets/25746e4c-6fde-42de-ade2-7ea4251014ad)

**details of old-style record format**
![IMG_1535](https://github.com/user-attachments/assets/95b6375d-9ad4-4440-a968-2e0f9c846a2b)

**details of new-style record format**
![IMG_1536](https://github.com/user-attachments/assets/64d5da91-7df0-404a-9b96-d0aa823c4c4f)

**inlined VS. externally stored field (TODO)**
