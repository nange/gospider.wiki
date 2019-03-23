## 准备工作

* golang1.11最新版本或者 1.12(推荐)
* NPM
* MySQL
* 安装工具 [packr](https://github.com/gobuffalo/packr) 

```
go get -u github.com/gobuffalo/packr/packr

▶ packr version
v1.24.0%
```
把 `$GOPATH/bin` 加到 PATH 路径里

## 开始安装

clone 项目到本地
```
git clone git@github.com:orangle/gospider.git

cd gospider
```

然后就是安装依赖
```
sh build.sh 
```

一路安装完了之后
```
cd _example

export GOSPIDER_DB_NAME=test
export GOSPIDER_DB_PASSWORD=''
./_example
```

当前配置都是通过环境变量传递给应用，其他可自定义的环境变量有 

* GOSPIDER_DB_HOST
* GOSPIDER_DB_PORT
* GOSPIDER_DB_USER
* GOSPIDER_DB_PASSWORD
* GOSPIDER_DB_NAME
* GOSPIDER_WEB_IP
* GOSPIDER_WEB_PORT

数据库的参数通过环境变量来设置，启动之后会自动生成表结构等

见证奇迹的时刻 打开浏览器访问 http://127.0.0.1:8080/admin 用户名密码为 `admin/admin`, 就能看到后台界面了
