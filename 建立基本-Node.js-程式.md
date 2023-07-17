* **npm init**
这会开始一个交互式过程，其中会询问一些项目的信息（例如项目名称、作者、版本等）。

一路回答问题，最后会生成一个 **package.json文件，其中包含了你的项目信息和依赖**。


* 編寫 my.js 程式

不管利用記事本或是會善用 IDE 做為開發的工具，建立一個 my.js 的檔案，輸入以下的語法

> my.js
```
var http = require('http');http.createServer(function(req, res){  res.writeHead(200, { 'Content-Type': 'text/html' });  res.write('<h1> Hello Helen, this is Node.js </h1>');  res.end('Hello world');}).listen(3232);console.log("HTTP Server is listening at port 3232");
```

* 啟動基本 Node.js 程式

接著打開命令提示字元，輸入 **node my.js**

之後就會看到 Http Server is listening at port 3232，這就代表有成功啟動

* 訪問 127.0.0.2:3232

可以看到 Hello world  頁面