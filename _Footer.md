### 编译
```
linux
make build-linux

MacOS
make build-darwin

winOS
make build-windows
```

### Example
```
添加一个新的节点
./pscf yaml -c ../sample.yaml --add server.prot=456 --type int
修改一个已经存在的节点
./pscf yaml -c ../sample.yaml --mod server.prot=457 --type int
如果节点存在则修改，不存在直接添加一个新的
./pscf yaml -c ../sample.yaml --set server.prot=459 --type int
删除节点
./pscf yaml -c ../sample.yaml --del server.prot
获取一个节点的值，打印出来
./pscf yaml -c ../sample.yaml --get server.prot

```