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
`emscripten::val` is initally used to manipulate js objects in browser.
In this mod, it's used to directly pack and unpack java arguments and call OC functions.

```
#include <emscripten/val.h>
#include <string>
using namespace emscripten;

int main() {
	val transposer =  val::global("proxy")(std::string("b4164cbb-1a4f-4b63-ab87-8403b75cdd89"));
	val result=transposer.call<val>("getStackInSlot", 1, 1);
	if(!result.isNull()){
        val::global("print")(result[0]);
        val::global("print")(result[0]["name"]);
        }
	return 0;
}
```

