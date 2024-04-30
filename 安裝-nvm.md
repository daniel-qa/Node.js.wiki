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
