# falcon-conf-sync.module.wiki
falcon-conf-sync 接口说明文档，便于快速开发子模块
这里描述的接口内容对应 falcon-conf-sync 版本为：0.2.0

# 注册handle
`type ModeInit func() (ModuleInterface, error)`

* 编写子模块时，必须要实现这个函数，然后到falcon-conf-sync的指定地方去注册这个函数。
* 返回值是方法的集合，有核心模块调用控制子模块。

### 注册位置
`falcon-conf-sync.src/registered.go`中
```go
import (
	// 注册模块
	testmodule "falcon-conf-sync.src/test_module"
)

var modulesFunc []module.ModeInit = []module.ModeInit{
	nodelist.NodeListInit,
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
子模块更不更新配置文件，由子模块自个决定。

## CfgInit(cfg []byte) error
第一次更新配置文件时，执行的函数，这里如果出错，整个程序都会启动不了。

## Run(data ModuleInfo) ModuleInfo
这个函数时模块真正运行的，它承担着子模块和核心模块的交互。
### 输入和输出
```go
type ModuleInfo struct {
	Status int     // 当前的执行的模块状态
	Step   int     // 子模块和核心模块的交互次数，也就是子模块执行了多次次
	Err    error   // 错误信息

	Data interface{}  // 传给核心模块的信息
	Ctx  interface{}  // 用户自定义的信息，每次交互完成后，这个信息返回给子模块。
}
```

### 子模块运行状态
```go
const (
	ModStart = iota  // 第一次执行子模块的状态
	ModReqApi        // http/https请求
	ModReadFile      // 子模块读取文件请求
	ModWriteFile     // 子模块写文件请求
	ModDone        // 子模块想结束工作是，传给核心模块的状态
)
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