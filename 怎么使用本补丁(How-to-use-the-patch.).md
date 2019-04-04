由于 `chai2010` 似乎不活跃，没有及时合并本 `pull request` ，我已放弃`pull request`，可以用一下方法使用本补丁：

### 在程序中导入该包：
```
import "github.com/rocket049/gettext-go/gettext"
```

### 方法1、使用`GOPATH`
go get -u -v github.com/rocket049/gettext-go/gettext

### 方法2、使用`go.mod`
无需手动安装
