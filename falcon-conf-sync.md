# falcon-conf-sync.module.wiki
falcon-conf-sync 接口说明文档，便于快速开发子模块。
这里描述的接口内容对应 falcon-conf-sync 版本为：0.2.0

# 注册handle
`type ModeInit func() (ModuleInterface, error)`

* 编写子模块时，必须要实现这个函数，然后到falcon-conf-sync的指定地方去注册这个函数。
* 返回值是方法的集合，用于核心模块调用控制子模块。

### 注册位置
`falcon-conf-sync.src/registered.go`中
```go
import (
	// 注册模块
	testmodule "falcon-conf-sync.src/test_module"
)

var modulesFunc []module.ModeInit = []module.ModeInit{
	testmodule.TestModuleInit, // 在这里注册handle
}
```



# 接口
子模块实例化一个对象给核心模块时，实例化对象必须包含的方法。
```go
type ModuleInterface interface {
	GetModName() string
	UpdataCfg(cfg []byte)
	CfgInit(cfg []byte) error
	Run(data ModuleInfo) ModuleInfo
}
```
## GetModName() string
子模块的名字，这个必须要有，而且和配置文件中的模块名字一致。核心模块靠模块名字，
将子模块的配置信息传递过去的。

## UpdataCfg(cfg []byte)
将动态的配置文件信息以字节流的形式，传给子模块。
子模块更不更新配置，由子模块自个决定。

## CfgInit(cfg []byte) error
第一次更新配置文件时，执行的函数，这里如果出错，整个程序都会启动不了。

## Run(data ModuleInfo) ModuleInfo
这个函数承担着子模块和核心模块的交互。
### 输入和输出
```go
type ModuleInfo struct {
	Status int     // 当前的执行的模块状态
	Step   int     // 子模块和核心模块的交互次数，也就是子模块执行了多少次
	Err    error   // 错误信息

	Data interface{}  // 请求的数据
	Ctx  interface{}  // 用户自定义的信息，每次交互完成后，这个信息返回给子模块。
}
```
请求的数据类型和模块状态码一定要对应，否则返回错误信息。

### 子模块运行状态
```go
const (
	ModStart = iota  // 第一次执行子模块的状态
	ModReqApi        // http/https请求
	ModReadFile      // 子模块读取文件请求
	ModWriteFile     // 子模块写文件请求
	ModDone        // 子模块想结束工作时，传给核心模块的状态
)
```
### api请求
```go
type ApiInfo struct {
	Path     string   // 请求版本号
	FileName string   // 请求路径
	Timeout  int      // 超时时间
	Header   map[string]string  // 特殊化的http头部定义

	Data []byte     // 返回的请求数据
}
```
请求错误码:

| http状态码 | 301  | 301  | 301  | 301  | 301  |
| --------- | ---- | ---- | ---- | ---- | ---- |

| 错误码  | 301  | 400  | 401  | 402  | 403  | 404  | 408  | 503  | 506  | 
| -----  | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| inf   | `√`  | `√`  | `√`  | `√`  | `√`  | `√`  | `√`  | `×`  | `√`  |
| tcp   | `×`  | `√`  | `√`  | `√`  | `√`  | `√`  | `√`  | `√`  | `√`  |
| dns   | `×`  | `√`  | `√`  | `√`  | `√`  | `√`  | `√`  | `√`  | `√`  |

* `√` - 支持的错误
* `×` - 不支持的错误


| http状态码 | 错误  |
| --------- | ---- |
| `401` | `鉴权失败(Unauthorized)` |
| `403` | `未授权(Forbidden)` |
| `304` |`没有任何更新`|
| `4xx or 5xx` | `服务器级别的错误` |


| 参数 | 默认值 | 备注 |
| ---- | ------ | ---- |
| `--api-base-url` | `https://api.letsvpn.work/` | |
| `--daemon` | false | 默认为前台执行 |
| `--logfile` | stdout | |
| `--level` | ERROR |
### 操作文件请求
对于子模块来说，操作文件时，想要得到操作的文件路径，有两种方法:
* Key == false时，由子模块提供文件的相对路径，核心模块找到真正的位置
* Key == true时，提供文件的key值，核心模块根据key值到对应的地方去找路径。
```go
type UpdataFile struct {
	FileName string    // 文件路径或者文件的key值
	Key      bool    
	FileType int      // 操作的配置文件类型

	Data interface{}  // 操作的文件数据
}
```
目前支持的文件类型：
* yaml
* csv
### yaml文件操作数据
yaml文件就是一个key-value操作
```go
type Yaml struct {
	Key   string
	Value string
}

```

### csv 文件操作数据
csv写文件的操作
```go
type Csv struct {
	Data []CsvData
}
```
# log
对于子模块的log日志规定:

* 第一个参数是模块名字
* 具体的错误信息
* 导入log日志包名 `import log "falcon-conf-sync.src/log"`

```go
func Debug(mod string, v ...interface{})
func Info(mod string, v ...interface{})
func Warn(mod string, v ...interface{})
func Error(mod string, v ...interface{})
```
# 例子

```go
type config struct {}

func TestModuleInit() (module.ModuleInterface, error) {
	cfg := new(config)
	return cfg, nil
}

// 接口实现
func (cfg *config) GetModName() string {
	return modName
}
func (cfg *config) UpdataCfg(data []byte) {
	log.Info(modName, "updata config")
}
func (cfg *config) CfgInit(data []byte) error {
	return nil
}

func (cfg *config) Run(data module.ModuleInfo) module.ModuleInfo {
	res := module.ModuleInfo{}
	res.Status = module.ModDone
	return res
}
```
更详细的例子查看`falcon-conf-sync.src/node_list`