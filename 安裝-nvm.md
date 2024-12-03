
* 查看 vue 版本
```
npm list vue
```
或在 package.json 中找到 vue 版本資訊

* 列出所有可用的 Node.js 版本（包括远程版本）

```
nvm ls-remote
```

* 安裝 node 版本

```
nvm use 18.16.0
```
要打完整版號，不然會有問題

vm ls ，前面要有星號，才是正確的

```
>nvm ls

  * 18.16.0 (Currently using 64-bit executable)
```

* **npm cache clean --force**
```
用于清理 npm 的缓存。它会移除本地存储的所有缓存数据，确保缓存不会导致安装依赖时出现问题。
```

* **npm dedupe**

```
通过移除重复的依赖包，减少磁盘占用，并优化依赖树的结构。

它会扫描 package-lock.json 或 npm-shrinkwrap.json 文件中的依赖关系。
尝试将重复的依赖提升到更高的层级（通常是 node_modules 的顶层），从而减少重复的包。
```
npm dedupe 只影响 node_modules 的文件结构，对生产环境没有直接影响

它不会修改 package.json，但可能会更新 package-lock.json。

* npm uninstall

```
npm uninstall vue-pdf

npm install pdfjs-dist@2.10.377
```

***

# 安裝 nvm

安装 nvm

在终端中输入以下命令安装 nvm：
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash
```

> 国内的用户如果网络对GitHub不友好，无法下载安装，可以使用这个

> curl -o- https://raw.fastgit.org/nvm-sh/nvm/v0.38.0/install.sh | bash

安装完成后，您需要重新启动终端或输入以下命令使 nvm 生效：

source ~/.bashrc



* [npm proxy代理問題](https://github.com/daniel-qa/Node.js/wiki/npm-proxy%E4%BB%A3%E7%90%86%E5%95%8F%E9%A1%8C)

* [版本衝突問題處理](https://github.com/daniel-qa/Node.js/wiki/%E7%89%88%E6%9C%AC%E8%A1%9D%E7%AA%81%E5%95%8F%E9%A1%8C%E8%99%95%E7%90%86)

* [Node 與 NPM 的版本對應](https://nodejs.org/zh-cn/download/releases)

* [建立基本 Node.js 程式](https://github.com/daniel-qa/Node.js/wiki/%E5%BB%BA%E7%AB%8B%E5%9F%BA%E6%9C%AC-Node.js-%E7%A8%8B%E5%BC%8F)

> * [初始化 node js app 環境](https://github.com/daniel-qa/Node.js/wiki/%E5%88%9D%E5%A7%8B%E5%8C%96-node-js-app-%E7%92%B0%E5%A2%83)

* 版本使用

**Node.js 專案使用的版本通常是由專案的根目錄下的 package.json 檔案來定義和管理的**。

在 package.json 檔案中，你可以指定專案所使用的各種相依套件的版本範圍。

這些相依套件的版本範圍可以使用符號和特定的語法來指定，例如：

```
^1.2.3：使用大於等於 1.2.3 且相容的版本，但不包括 2.0.0 及以上的版本。
~1.2.3：使用大於等於 1.2.3 且小於 1.3.0 的版本。
1.2.x：使用大於等於 1.2.0 且小於 1.3.0 的版本。
```
當你**執行 npm install 或 npm ci 指令來安裝專案相依套件時，Node.js 會根據 package.json 中定義的版本範圍，從 NPM（Node Package Manager）下載符合範圍的相依套件**。

這種方式可以**確保整個專案使用的相依套件都是相容且測試過的版本，從而確保專案的穩定性和一致性**。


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
