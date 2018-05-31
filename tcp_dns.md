### tcp_dns
跨平台的dns查询库(只支持A记录查询)

### tcp_dns工作原理


### 特色
1. 跨平台
2. 支持验证ip功能
3. 支持udp和tcp查询
4. 支持同时查询多个dns服务器
### 编译静态库
* src目录下：make
* 静态库生成在bin目录下
### 接口使用
```c
包含头文件：
#include "./src/read_dns.h"
```