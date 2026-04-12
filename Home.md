### Setup Emscripten SDK
**If you use Windows, just download the mod with '-win' suffix, it contains prepacked Emscripten SDK for Windows.**

First, you should install python3 of version 3.6 or higher.<br>
For Windows users, you can python3 in Microsoft Store.<br>
For linux users, you are likely to have preinstalled python.<br>
You do not have to use pip so using system python3 is okay, just proceed.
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
Then upload this file to OpenComputers DiskDrive root dir and rename it to 'init.wasm'.<br>
Insert a WASM CPU to the Case, it will run the .wasm file from the first DiskDrive that has 'init.wasm' in its root directory.<br>
WASM CPU does not support OS, it's like baremetal.

[Host API](https://github.com/reobf/WASM4OC/wiki/Host-API)<br>
[Emscripten C Guide](https://github.com/reobf/WASM4OC/wiki/Emscripten-.c-File-Coding-Guide)<br>
[Emscripten CPP Guide](https://github.com/reobf/WASM4OC/wiki/Emscripten-.cpp-File-Coding-Guide)<br>
[Examples](https://github.com/reobf/WASM4OC/tree/master/wasm_examples)
