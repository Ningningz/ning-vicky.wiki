
## npm

[TOC]

[什么是npm？](http://coloration.cc/npmjs-documentation/2016/03/29/publishingNpmPackages.html)

### 开发npm包
#### 1、npm init
新建一个工作目录，例：e:\js,进入工作目录，使用cmd，输入npm init，按照提示一步步输入即可，会在工作目录中，初始化package.json文件。

```
{
  "name": "vicky-npm",
  "version": "1.0.2",
  "description": "打印值",
  "main": "a.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "Vicky",
  "license": "MIT",
  "repository": ""
}
```


#### 2、写个简单的模块
依照commonJs的规范

在工作目录新建一个a.js 文件，
```
function hello(name){
    console.log("hello"+name)
}
exports.hello =hello;
```
建一个b.js文件。代码：

```
let h = require("./a");
h.hello("vicky");
```
用node执行，
执行代码：

```
E:\js\node
> var a = require("./b")
hellovicky
```
#### 3、将开发模块传到npm上
**创建用户**

为了发布你的 npm 包，你必须有一个 npm 注册中心的账号。如果你现在还没有，那么可以通过使用 `npm adduser` 来创建一个。如果你已经在网页上创建了一个账号，请使用 `npm login` 在客户端存储你的凭据信息。

**发布npm包**

用 `npm publish` 发布包。

需要注意的是，目录中的所有东西都将会被包含到包中，除非像 npm-developers 中的描述一样在 .gitignore 或者 ` .npmignore` 文件显示地声明（忽略）这些东西。

**更新npm包**

当你对包内容做了更改，可以使用 `npm version <update_type>` 来更新你的包， update_type 是一种语义版本发布类型，补丁 ，小改动，或者重大更改。这个命令将改变 package.json 中的版本号。注意如果你有一个Git仓库这个操作也会添加一个此版本号的标签。

更新版本号之后，你可以再次执行 `npm publish` 来发布。

**下载传上去的npm包**

需要将上传的文件中package.json中的repository中，添加type和url,使用`npm install vicky-npm`下载



```
{
  "name": "vicky-npm",
  "version": "1.0.2",
  "description": "打印值",
  "main": "a.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "Vicky",
  "license": "MIT",
  "repository": {
      type:"git",
      url:"https://github.com/Ningningz/ning-vicky"
  }
}
```

