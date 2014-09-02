Librcd comes with two datastructures built in: dictionaries (fstring -> data maps) and linked lists.

Dictionaries have type `dict(X)*`, where X is the type of the data (the preprocessor converts this to an internal name `struct __rcd_dict__X`). Internally, dictionaries are based on red-black trees, which makes lookups, insertions and deletions take O(log N) time each. Librcd does have hashmaps (hmap.h), but they are not used here, to avoid potential [performance gotchas](http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2011-4885) in the common case. When iterating over a dictionary, the order will be the same as the order of insertion. (This is maintained by a linked list inside the tree.) All dict operations are macros, and generally take as parameters the dict to operate on together with its type. Here is an example:

```c
dict(int)* d;
dict_replace(d, int, "key1", 5);
dict_replace(d, int, "key2", 3);
dict_foreach(d, int, k, v) {
    DBG(k, " = ", v);
    dict_delete_current(d, int);
}
```

TODO why not arrays?, https://stackoverflow.com/questions/16831605/strange-compiler-warning-c-warning-struct-declared-inside-parameter-list