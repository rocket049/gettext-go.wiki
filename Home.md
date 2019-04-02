由于 `chai2010` 似乎不活跃，没有及时合并本 `pull request` ，可以用一下方法使用本补丁：

### 1、使用`GOPATH`
*请按照实际情况替换`GOPATH`*
```
mkdir -p GOPATH/src/github.com/chai2010
cd GOPATH/src/github.com/chai2010
git clone --depth 1 https://github.com/rocket049/gettext-go
```

### 2、使用`go.mod`
在`go.mod`文件种增加一行：
```
replace github.com/chai2010/gettext-go => github.com/rocket049/gettext-go latest
```

### 在程序中导入该包：
```
import "github.com/chai2010/gettext-go/gettext"
```