# packed
By default, [`structures`](Structures-v2.4) contain padding in order to improve access performance. 

The `packed` keyword can be used to disable [`struct`](Structures-v2.4) padding.
```
packed struct MyFileHeader (magic ushort, version uint, offset1, offset2 usize)
```
This is good for values that will be stored on disk or sent over the network.