## 代码规范
1. gofmt格式化代码缩进
```shell
gofmt 目录名或文件名
```
2. golint检查代码规范
``` shelll
apt install golint
golint 目录名或文件名
```
3. goimports检查导入包
``` shell
apt install golang-golang-x-tools
goimports
```
4. go vet
```
go vet <directory|files>
```

- https://github.com/golang/go/wiki/CodeReviewComments
- https://github.com/uber-go/guide/blob/master/style.md
   - https://zhuanlan.zhihu.com/p/86410535
