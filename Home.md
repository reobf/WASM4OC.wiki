### Setup Emscripten 
```
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
emsdk install latest
emsdk activate
```
Problem installing on Windows? <br>
Get one from [BaiduNetdisk](https://pan.baidu.com/s/1Nj6KFtRn9WzioFqjW-kFdQ?pwd=9gq6) or [GoogleDrive](https://drive.google.com/file/d/1XuwJdx2S3FxLnn4wZj6vv_-sXXCdJQEv/view?usp=sharing)
, this one contains pre-installed deps, just run `emsdk activate`.


Then environment varibles are set, you can:
```
emcc source.c -o output.wasm
em++ source.cpp -o output.wasm
```
Then upload this file to Opencomputers DiskDrive and rename it to 'init.wasm'.<br>
Insert a WASM CPU to the Case, it will run the .wasm file from the first DiskDrive that has 'init.wasm' in its root directory.<br>
WASM CPU does not support OS, it's like baremetal.

[Host API](https://github.com/reobf/WASM4OC/wiki/Host-API)<br>
[Emscripten C Guide](https://github.com/reobf/WASM4OC/wiki/Emscripten-.c-File-Coding-Guide)<br>
[Emscripten CPP Guide](https://github.com/reobf/WASM4OC/wiki/Emscripten-.cpp-File-Coding-Guide)<br>
[Examples](https://github.com/reobf/WASM4OC/tree/master/wasm_examples)
