* **安裝 node.js**

安装非常简单。请以root或者具有sudo权限的用户运行命令sudo apt install nodejs build-essential -y。

最后运行命令nodejs --version打印Node.JS的版本，验证Node.JS的安装是否成功。

```
sudo apt update
sudo apt install nodejs build-essential -y
nodejs --version
```

* 何謂 Node.js

Node.js 是以 **JavaScript 語言為基礎**，是一個開放的原始碼 (Open Source) 的**應用程式框架 (Application Framework)**。

```
Node.js 是一個高效能、易擴充的網站應用程式開發框架 (Web Application Framework)。它誕生的原因，
是為了讓開發者能夠更容易開發高延展性的網路服務，不需要經過太多複雜的調校、效能調整及程式修改，
就能滿足網路服務在不同發展階段對效能的要求。

在眾多後台語言中，選擇 Node.js 的原因有以下幾點：

可自己寫 web server
高效能「非同步IO」不會延遲等待
低耗能(需要時再取得資源)
第三方模組支援
入門簡單
```

1. 安裝 Node.js
安裝 [Node.js](https://nodejs.org/en/) ，這裡有兩個版本分別為穩定版和最新版，這可以具你的喜好安裝，作者是安裝最新的版本。

若要檢查 Node.js 是否正確安裝，可以使用以下的指令：

```
node -v
```

## 安裝最新版Node.js & NPM於Ubuntu 20.04 LTS(PPA安裝)

1. 步驟一、新增Node.js PPA

* 安裝LTS版本
```
sudo apt-get install curl
curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -
```
成功新增Node.js PPA後，就可以執行下個步驟，安裝Node.js啦。

2.步驟二、安裝Node.js至Ubuntu

執行以下命令以開始安裝。
```
sudo apt-get install nodejs
```

3.步驟三、檢查Node.js & NPM版本

輸入以下指令檢查你安裝的版本/狀態，若安裝成功就會直接顯示出目前系統上的版本號。
```
node -v
```
顯示結果：v18.12.1  或  v19.3.0
```
npm -v
```
顯示結果：8.19.2

以上，安裝/環境建制就大功告成啦！