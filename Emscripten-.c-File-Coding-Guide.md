### Setup Emscripten 
```
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
./emsdk install latest
./emsdk activate
```
Then environment varibles are set, you can:
```
emcc source.c -o output.wasm
em++ source.cpp -o output.wasm
```
Then upload this file to Opencomputers DiskDrive and rename it to 'init.wasm'.<br>
goto `minecraft/saves/MyWorld/opencomputers/address_of_disk/`<br>
Unmount the disk and re-mount it to fresh the cache.<br>
Turn on the Computer with WASM CPU installed, then it will boot from function `main`.<br>
If you are playing on server, you can use 'wasm-dis' to convert wasm file to readable wat file.<br>
Use a Lua Computer, `touch init.wat`, `edit init.wat`, paste those chars to it and save it.<br>
Then use Compiler Card to compile it to a wasm file.

### Import Host API
Use `__attribute__((import_module("env"), import_name("function")))`.
<br>e.g.
```
__attribute__((import_module("env"), import_name("int")))
extern __externref_t toInt(int ptr);

__attribute__((import_module("env"), import_name("malloc")))
extern void* jmalloc(int v);
```
From WASM's perspective, all pointers are 32-bit integer, so you can replace `void*` with `int` and vice sersa.<br>

Note: `__externref_t` is a special type that represents a Java Object, it cannot be casted to any normal c type.<br>
Holding a `__externref_t` will prevent the corresponding Java Object from GCed.<br>
`__externref_t` can only be hold by local values, and has no pointer or array type (this is a restriction of Emscripten).<br>

### Interactions with OC
The most important host function is 'OC_invoke'.<br>
It takes a `__externref_t` of Java List and returns a `__externref_t` of Java List.<br>
You need to convert arguments to Java Objects first, then use 'packN' to convert those Java Objects to a Java List.<br>
the returned Java List can be read by 'get' and 'size', you might want to convert them back to c types before use.<br>

Note: when you convert cstring to Java String, you are requested to pass a malloc function pointer.<br>
You are free to pass the Emscripten implementation, but it's better to use the host funcion `malloc`, it's implemented in Java.<br>
If you use the host funcion `malloc`, remember use host funcion `free`(also Java implemented) to release it rather than Emscripten `malloc`!



