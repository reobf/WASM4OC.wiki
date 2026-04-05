### Compile .cpp file
```
em++ source.cpp -o output.wasm --bind
```
For better performance, use -O3. You mostly want this, this will speed up execution speed by at least 1000%.
```
em++ source.cpp -o output.wasm --bind -O3
```
You can use host java implementation of malloc to replace the emscripten malloc.
<br>Put those at the start of your .cpp file.
```
#include <cstddef>
extern "C" {
__attribute__((import_module("env"), import_name("malloc")))
extern void* jmalloc(size_t size);
__attribute__((import_module("env"), import_name("free")))
extern void jfree(void* ptr);

void* malloc(size_t size) {
	return jmalloc(size); 
}
void free(void* ptr) {
	jfree(ptr);
}
}
```
Use command:
```
em++ source.cpp -o output.wasm -sMALLOC=none --bind -O3
```

### Emscripten val.h support



