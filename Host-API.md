### env:func cstring(char *pointer)(__externref_t jhandle)
Pass a pointer of a c-style string (ends with '/0'), convert it to a Java string handle.
### env:func string(char *pointer, int size)(__externref_t jhandle)
Pass a pointer of a string and its length, convert it to a Java string handle.
### env:func wasm_cstring(__externref_t jhandle, void* (*mallocp)(int))(char *rpointer)
Pass a Java string handle and a pointer to a malloc function, returns pointer of wasm c-style string.
### env:func wasm_string(__externref_t jhandle, void* (*mallocp)(int))(struct{char *rpointer; i32 rlength;} *ret)
Same as previous, but in modern style.<br>
Keep in mind that 'ret'&'ret.rpointer' should be freed by env:free, or it will cause memory leak.
### env:func malloc(int size_in_bytes)(void *pointer)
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
### env:func free(void *pointer)(void)
Free memory allocated by malloc.<br>
Do not pass pointers allocated by C-malloc if you use C source file, it will not work.
### env:func print(int value)(void)
Print a signed 32-bit integer on OpenComputers Screen.
### env:func printJava(__externref_t jhandle)(void)
Print the toString() result of java Object on OpenComputers Screen.
### env:int ops
The remaining opcode limit this tick. Read-only, do not set.
### env:func yield()(void)
Yield. Stop executing codes this tick.<br>
Calling yield() will give you more ops next tick, to encourage user to use ops carefully.(not implemented yet)
### env:OC_invoke(__externref_t args)(__externref_t returnval)
Call OC function.<br>
'args' is a handle of Java List.
It goes like:
```
__externref_t returnval=OC_invoke(pack5(cstring(address),cstring(functionName),int(int_arg),cstring(string_arg),double(double_arg)))
// note: 'int' is the name of a host function, not casting it to integer, you might use another valid identifier
```
It's like doing those in Lua:
```
returnval=component.list[address].functionName(int_arg,string_arg,double_arg)
```
The return value is another handle of Java List, containing all returned values.
### env:OC_invoke(__externref_t address, __externref_t functionName, __externref_t args)(__externref_t returnval)
Just like the previous one, but with explict address and function.<br>
You can only import one of those two versions. (WASM does not support overloads)

### env:packN(__externref_t args0, __externref_t args1, ...)(__externref_t list)
N is an integer.<be>
N being the number of argumnets it will take, it packs those Java Objects to a Java List.
### env:get(__externref_t list, int index)(__externref_t returnval)
Get a Java Object from the list.
### env:size(__externref_t list)(int size)
Get the size of the Java List.
### env:type(__externref_t jhandle)(int size)
Get the type of the Java Object.<br>
Return value is a magic number.<br>
int:1<br>
long:2<br>
float:3<br>
double:4<br>
Java List:5<br>
Java Map:6<br>
Unknown:0<br>
### env:int(int value)(__externref_t jhandle)
### env:long(long value)(__externref_t jhandle)
### env:float(float value)(__externref_t jhandle)
### env:double(double value)(__externref_t jhandle)
Number to Java Object.
### env:wasm_int(__externref_t jhandle)(int value)
### env:wasm_long(__externref_t jhandle)(long value)
### env:wasm_float(__externref_t jhandle)(float value)
### env:wasm_double(__externref_t jhandle)(double value)
Java Object to Number.