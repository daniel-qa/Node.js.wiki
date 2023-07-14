* **npm ERR! code E404**

```
你遇到的错误信息 "npm ERR! code E404" 表示你正在通过 npm（Node Package Manager）安装或访问的包在注册表中找不到。

以下是可能导致此错误的一些原因以及一些故障排除步骤：

包名称不正确：确保在运行 npm 命令时输入了正确的包名称。仔细检查包名称是否有任何拼写错误或拼写错误。

包未发布或已移除：有可能你正在尝试安装的包已经从 npm 注册表中取消发布或移除。验证一下该包是否仍然存在于 npm 注册表中。

网络问题：检查你的网络连接是否正常。尝试使用其他网络连接或等待一段时间后重试。

如果以上步骤都没有解决问题，你可以尝试以下操作：

清理 npm 缓存：运行 npm cache clean --force 命令清理 npm 缓存，然后再次尝试安装包。

更新 npm 版本：使用 npm install -g npm 命令更新 npm 到最新版本，然后再尝试安装包。

使用镜像源：如果你的网络环境有限制或存在访问问题，可以尝试使用其他镜像源来安装包。
```

* 例如，使用 **npm install --registry=https://registry.npm.taobao.org** 命令来使用淘宝镜像源。

```
如果问题仍然存在，可能是由于包的问题或其他特定情况导致的。你可以提供更多的上下文信息以便我能够更好地帮助你解决问题。
```



* 設定 npm 使用代理伺服器

輸入兩行指令即可設定完畢：
```
npm config set https-proxy http://10.0.0.1:8080
npm config set proxy http://10.0.0.1:8080
npm config set strict-ssl false
```
* 取消設定 Proxy 的方法：
```
npm config delete https-proxy
npm config delete proxy
npm config delete strict-ssl
```
***

https://shazi.info/npm-%E8%A8%AD%E5%AE%9A-proxy-%E7%9A%84%E6%96%B9%E5%BC%8F/


* NPM 設定 Proxy 的方式

昨天剛好在幫忙同事看一個 npm install 卡住的問題，原本以為 npm install 會吃 export 的 http proxy 設定，同步觀察 Proxy 發現 npm 根本不吃系統環境變數。

 

然後查了一下 npm 跑 proxy 的方法，記錄在以下



* 查看 npm 的設定

```
$ npm config list
```

* 設定 npm 用 Proxy

```
$ npm config set proxy http://proxy.company.com:8080
$ npm config set https-proxy http://proxy.company.com:8080
``` 

npm 的 proxy 變數有點奇怪，多數是使用 http_proxy/https_proxy，但 npm 與眾不同，所以要特別注意。