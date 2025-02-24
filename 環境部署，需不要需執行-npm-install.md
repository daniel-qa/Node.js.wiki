# 環境部署，需不要需執行 npm install


* **composer install 是 PHP 生態系的包管理工具，安裝的是 PHP 後端的依賴包，通常用於 Laravel、Symfony 等框架的後端開發。**

* **npm install 是 Node.js 生態系的包管理工具，安裝的是前端的依賴包，常見於 Vue、React 等前端框架的開發。**

如果你的專案是 Vue 3，npm install 會安裝如 vue、element-plus、axios 等前端模組；而如果後端有 PHP 服務，composer install 則安裝如 laravel/framework、guzzlehttp/guzzle 等後端套件。


**在建置 Docker 映像檔（Dockerfile）時，是否需要執行 composer install 和 npm install，取決於你的專案結構和 Dockerfile 設計。**


## 何時不需要執行？

**若已在本機執行過 composer install 和 npm install，並將 vendor 及 node_modules 資料夾一同打包進 Docker（不推薦），則 Dockerfile 內可略過這些指令。**
**若前端已經建置好（如 dist 目錄已存在），則無需再次安裝。**


## 最佳做法

**若前端在本地已經打包好，只需複製 dist，不需要執行 npm install。**

**若要在 Docker 中建置，則執行 npm install 並打包後再部署。**