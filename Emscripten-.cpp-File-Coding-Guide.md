### Compile .cpp file
If you use Emscripten val.h, remember to use '--bind'.
```
em++ source.cpp -o output.wasm --bind
```
For better performance, use -O3. You mostly want this, this will speed up execution speed by at least 1000% by disabling runtime checkes.
```
em++ source.cpp -o output.wasm --bind -O3
```


### Emscripten val.h support
You are using c++ now, forge about the c and WASM extref!<br>
Emscripten `val` gives you a better way to interfact with OC!<br>
You can still use the host functions mentioned in the previous c guide though.<br>
But keep in mind that WASM extref is different from `val`, and won't work together.
```
#include <emscripten/val.h>
```
### val::global("proxy")
Get a proxy of a OC component, just like the 'component.proxy(address)' in OC Component API.<br>
It a callable object:<br>
`val transposer =  val::global("proxy")(std::string("b4164cbb-1a4f-4b63-ab87-8403b75cdd89"));`
<br>Then:<br>
`val result=transposer.call<val>("getStackInSlot", 1, 1);`
<br>The result is a `Map`, get return values by index:<br>
```
val value0=std::string name=result[0];// 0 means the first value  
std::string name=value0["name"].as<std::string>();
```
You might want to check it before use...
```
if(!result[0].isNull()){
// do stuff....
}
```
### val::global("component")
```
val allTransformersAddress=val::global("component").call<val>("ofType",std::string("transposer"));
//val allTransformersAddress=val::global("component").call<val>("list");//get ALL components, without filter
if(!allTransformersAddress[0].isNull()){
std:string address = allTransformersAddress[0].as<std::string>();
}
```

### Map
Return values of calls to proxy object is a Map.<br>
Use indexer to get its values.<br>
```
val value=map[0];
```
Cast from val to cpp types
```
val value=map[0];
int mightbeInt=value.as<int>();
std::string mightbeString=value.as<[int](std::string)>();
```
Special property 'length' indicates its length.
```
int len=map["length"];
```
Uset 'set' to set, if needed
```
map.set(0,123);
//map[0]=123;// this won't work
```
Create a new Map
```
val obj = emscripten::val::object();
```

### val::global("print")
Print a val on the Opencomputer Screen.
```
val::global("print")(std::string("Hello world!"));
val::global("print")(transposer.call<val>("getStackInSlot", 1, 1));// You can print a Map, too.
```



### Exception Handling
To use exception handling, add `-fwasm-exceptions` and `-sWASM_LEGACY_EXCEPTIONS=0` to force use modern exception handler.<br>
Legacy exception handler is not supported by chicory.
```
em++ source.cpp -o output.wasm -fwasm-exceptions -sWASM_LEGACY_EXCEPTIONS=0
```
Add those to the front of your code:<br>
Chicory cannot throw a WASM/C++ exception, so you have to export a callback funcion named 'throw'.
```
__attribute__((export_name("throw")))
void throw_exception(const char* msg) {
    std::string s(msg);// 'msg' will be freed outside this scope, so copy it!
    throw s;// please throw here, do not return normally
}
```
Then you can catch exceptions:
```
proxy = val::global("proxy");
transposer =  proxy(std::string("1cd798bb-7b1f-4af4-a773-ad6aee2614ea"));
try{
    transposer.call<val>("getStackInSlot", 1, -1);
}catch(std::string& e){
// handle the error
}
```
If you did not export a function called 'throw', the CPU will shutdown if an error occurs.<br>
If you did not throw in 'throw', the CPU will also crash.



### Optimization
You can use host java implementation of malloc to replace the emscripten malloc.
<br>This will save you opcodes.
<br>The host java implementation malloc will return address with the second highest bit(0b0100_0000_0000_0000_0000_0000_0000_0000) set to 1
<br>

<br>To replace the system malloc, put those at the start of your .cpp file.
```
#include <cstddef>
extern "C" {
// import host functions
__attribute__((import_module("env"), import_name("malloc")))
extern void* jmalloc(size_t size);
__attribute__((import_module("env"), import_name("free")))
extern void jfree(void* ptr);
// malloc&free cannot be extern, or the em++ compiler will complain
void* malloc(size_t size) {
	return jmalloc(size); 
}
void free(void* ptr) {
	jfree(ptr);
}
}
```
Then use command to disable emscripten malloc:
```
em++ source.cpp -o output.wasm -sMALLOC=none
```
or you can use `--host-malloc` or `-hm` instead<br>
This argument will append those code to the front of your code and enable `-sMALLOC=none`<br>
Note:this is not a standard em++ argument!<br>

Use Link-Time Optimization
```
em++ source.cpp -o output.wasm -flto
```
Use bulk memory Optimization (important! especially you use lots of string operations)
```
em++ source.cpp -o output.wasm -mbulk-memory
```
Disable assertions and checks
```
em++ source.cpp -o output.wasm -sASSERTIONS=0 -sSTACK_OVERFLOW_CHECK=0
```
Use recommanded arguments `--recommanded` or short for `-R`
```
em++ source.cpp -o output.wasm --recommanded
em++ source.cpp -o output.wasm -R
```
`-R` is equivalent to
`--bind -O3 -sASSERTIONS=0 -sSTACK_OVERFLOW_CHECK=0 -mbulk-memory -flto`<br>
Note:this is not a standard em++ argument!<br>

### Debugging
Note: use `-gsource-map` to generate the sourcemap file.<br>
When program crashes, cpu will search for 'init.wasm.map' to generate debug stacktrace info.<br>
Using `-O3` will make stacktrace unreadable, try lower the optimization level if you want to debug.