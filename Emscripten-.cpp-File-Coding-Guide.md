### Compile .cpp file
```
em++ source.cpp -o output.wasm --bind
```
For better performance, use -O3. You mostly want this, this will speed up execution speed by at least 1000%.
```
em++ source.cpp -o output.wasm --bind -O3
```


### Emscripten val.h support
You are using c++ now, forge about the c and WASM extref!<br>
Emscripten `val` gives you a better way to interfact with OC!<br>
You can still use the host functions mentioned in the previous c guide though.<br>
But keep in mind that WASM extref is different from `val`, and won't work together.

#include <emscripten/val.h>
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

### val::global("print")
Print a val on the Opencomputer Screen.
```
val::global("print")(std::string("Hello world!"));
val::global("print")(transposer.call<val>("getStackInSlot", 1, 1));// You can print a Map, too.
```


### Optimization
You can use host java implementation of malloc to replace the emscripten malloc.
<br>This will save you opcodes.
<br>Put those at the start of your .cpp file.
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
Use command to disable emscripten malloc:
```
em++ source.cpp -o output.wasm -sMALLOC=none --bind -O3
```
or you can use `--host-malloc` or `-hm` instead<br>
This argument will append those code to the front of your code and enable `-sMALLOC=none`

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