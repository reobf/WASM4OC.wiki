### env:func cstring(i32 pointer)(__externref_t jhandle)
Pass a pointer of a c-style string (ends with '/0'), convert it to a Java string handle.
### env:func string(i32 pointer, i32 size)(__externref_t jhandle)
Pass a pointer of a string and its length, convert it to a Java string handle.
### env:func wasm_cstring(__externref_t jhandle, intptr32/i32(*)(i32) mallocp)(i32 pointer)
Pass a Java string handle and a pointer to a malloc function, returns pointer of wasm c-style string.
### env:func wasm_string(__externref_t jhandle, intptr32/i32(*)(i32) mallocp)(struct{i32 *rpointer, i32 rlength} *ret)
Same as previous, but in modern style.<br>
Keep in mind that 'ret'&'ret.rpointer' should be freed by env:free, or it will cause memory leak.
### env:func malloc(i32 size_in_bytes)(i32 pointer)
Allocate a memory block of required sized in a special area.<br>
The addresses allocated by this function use bit mask 0x80000000 (highest bit) to tell it from normal ones.<br>
You can use this as normal 'malloc' function, like passing the function pointer to wasm_cstring.<br>
Bytes are guaranteed to be 0.<br>
Note: DO NOT read/write across the memory block or it will crash!<br>
e.g. 
```
byte *a=malloc(1);
byte *b=malloc(1);
printf("%td",b-a);//even if this shows 1
short c=*a;//this will crash
```
### env:func free(i32 pointer)(void)
Free memory allocated by malloc.<br>
Do not pass pointers allocated by C-malloc if you use C source file, it will not work.
### env:func print(i32 value)(void)
Print a signed 32-bit integer on OpenComputers Screen.
### env:func printJava(__externref_t jhandle)(void)
Print the toString() result of java Object on OpenComputers Screen.
### env:i32 ops
The remaining opcode limit this tick. Read-only, do not set.
### env:func yield()(void)
Yield. Stop executing codes this tick.<br>
Calling yield() will give you more ops next tick, to encourage user to use ops carefully.(not implemented yet)
### env:OC_invoke(i32 apointer, i32 alength)(struct{i32 *rpointer, i32 rlength} *ret)
Call OC function.<br>
'apointer' is a pointer to an array of jhandles, 'alength' being its length.
It goes like:
```
OC_invoke({address,functionName,args0,args1,args2},5)
```
It's like doing those in Lua:
```
component.list[address].functionName(args0,args1,args2)
```

The return value is a struct, rpointer is a pointer to an array of jhandles, 'rlength' being its length. <br>
Keep in mind that 'ret'&'ret.rpointer' should be freed by env:free, or it will cause memory leak.
