# Usage

---

## Function in the "simulationwhell.c"

### Function `unsigned swInit();`

This function will initialize this library. You HAVE TO call it before you use other functions, which are in this library. If there had beed initialized this library, this function will return a value named `_ALREADY_INIT`. And that value means that you might do something wrong. If you got a value named `FUNC_FINISH_` , you successfully calles this function.

### Function  `unsigned swDestory();`

This function will 'destory' this library. When your program is going to end, you need call this function. If this function successfully destory what it is going to destory, it will return the value named `FUNC_FINISH_`. But if you got a value named `_NEED_FREE`, that means you need to free the memorys you had alloced from this library.

### Function `void* swalloc(size_t t);`

If you need some memory to do something, you can use this function to alloc. You need to check the pointer which you get from this function. if it is 0, that means there are somethings wrong, and you need to call the function named `getError` to get the error.

If the error code is a value named `_NEED_INIT`, that means you forgot init library before you call this function.
If the error code is a value named `MEMORY_ALLOC_FAIL`, that means there might have all kinds of error, however which, we do not know.