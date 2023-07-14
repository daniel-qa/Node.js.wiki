*設定 npm 使用代理伺服器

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