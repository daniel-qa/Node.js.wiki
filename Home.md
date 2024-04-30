* [安裝 nvm](https://github.com/daniel-qa/Node.js/wiki/%E5%AE%89%E8%A3%9D-nvm)


***

> 版本不匹配訊息
```
npm v9.8.0 does not support Node.js v17.3.1. 
```

> 指定安裝 npm 版本

```
npm install -g npm@<version>

npm install -g npm@9.7.2

npm -g install npm@8.19.3

```

* **npm 和 nvm**

**npm（Node Package Manager）和nvm（Node Version Manager）是与 Node.js 相关的工具，它们的功能和作用是不同的**。

npm：npm 是 Node.js 默认的软件包管理器。它允许开发者在项目中安装、管理和分享代码包（也称为模块）。通过 npm，您可以轻松地从 npm 仓库安装第三方模块，并管理项目的依赖关系。npm 还提供了一些命令，例如运行脚本、发布自己的模块等。npm 是 Node.js 生态系统中非常重要的组成部分，它是大多数 Node.js 开发者的首选软件包管理工具。

nvm：nvm 是 Node.js 版本管理器，它允许您在同一台计算机上安装和切换不同版本的 Node.js。通过 nvm，您可以轻松地在系统中管理多个 Node.js 版本，而无需手动更改系统环境变量。nvm 还允许您在不同项目之间切换 Node.js 版本，以满足特定项目的需求。这对于在不同的项目中使用不同的 Node.js 版本的开发者来说非常有用，或者对于测试应用程序在不同 Node.js 版本下的兼容性也很有帮助。

* 总结：

```
npm 是 Node.js 的软件包管理器，用于安装、管理和分享代码包。

nvm 是 Node.js 版本管理器，用于安装和切换不同版本的 Node.js。
```
请注意，**npm 和 nvm 是独立的工具，它们可以一起使用，但并不互相依赖**。您可以使用 npm，而无需安装或使用 nvm。相反，如果您使用 nvm 管理 Node.js 版本，那么 npm 将随着每个 Node.js 版本的安装而自动包含在内。



* [Node.js 入門介紹](https://github.com/daniel-qa/Node.js/wiki/Node.js-%E5%85%A5%E9%96%80%E4%BB%8B%E7%B4%B9)

***

### 自定義啟動指令

npm run serve

```
npm start 是預設的啟動命令，當你運行 npm start 時，它會尋找應用程序的預設啟動腳本。
npm run serve 則是一個自定義的命令，通常用於特定的開發流程或者特定的應用程序配
```