# npm run dev 和 npm run prod 的指令差異

* node_module 移除重裝

* npm run prod 指令的 NODE_ENV 的差異

***

package.json，會定義 dev 和 prod 的指令參數

例如:
```
{
    "private": true,
    "scripts": {
        "dev": "npm run development",
        "development": "NODE_ENV=development node_modules/webpack/bin/webpack.js --progress --hide-modules --config=node_modules/laravel-mix/setup/webpack.config.js",
        "watch": "NODE_ENV=development node_modules/webpack/bin/webpack.js --watch --progress --hide-modules --config=node_modules/laravel-mix/setup/webpack.config.js",
        "watch-poll": "npm run watch -- --watch-poll",
        "hot": "NODE_ENV=development node_modules/webpack-dev-server/bin/webpack-dev-server.js --inline --hot --config=node_modules/laravel-mix/setup/webpack.config.js",
        "prod": "npm run production",
        "production": "NODE_ENV=production node_modules/webpack/bin/webpack.js --no-progress --hide-modules --config=node_modules/laravel-mix/setup/webpack.config.js",
        "test": "jest --setupFiles dotenv/config",
        "dev:test": "npm run test && npm run dev",
        "prod:test": "npm run test && npm run prod"
    },
```

***

**npm run prod（這通常是針對生產環境的構建指令），Webpack 會進行 tree shaking**

前提是你已經正確設定了你的構建配置。

Tree shaking 是一個用來移除未使用代碼的過程，通常發生在生產環境的構建過程中，

**尤其是對於 ES 模塊（ESM）進行處理時**。

**Webpack 和其他構建工具（如 Rollup）會根據靜態分析，去除那些沒有被實際引用的代碼。**

要確保這個過程順利進行，你可以檢查以下幾點：

### 使用 ES6 模塊：

Tree shaking 通常基於 ES6 的 import 和 export 來進行，因此確保你的代碼中使用的是這些語法，**而不是 require 或 module.exports。**

### 設定 mode:

 'production'：Webpack 在生產模式下會自動啟用一些優化，例如壓縮代碼、去除未使用代碼等，這樣 Tree shaking 就會自動生效。

### 確認 sideEffects 設定：

某些庫或文件可能會有副作用，這會影響 Tree shaking。

**你可以在 package.json 中設定 sideEffects，指明哪些文件有副作用，這樣 Webpack 就不會錯誤地刪除它們。**

範例如下：

```
{
  "sideEffects": ["*.css", "*.scss", "*.js"]
}
```
如果你有使用如 Vue、React 這類框架，並且遵循這些最佳實踐，Webpack 會根據你的代碼自動進行 Tree shaking。


***

## sideEffects 的三種情境設置

### 1 設定 sideEffects 為 false

沒有副作用，可以放心刪除死碼。

如果你確定專案中沒有副作用的檔案（例如純函數庫），可以將 sideEffects 設為 false。這樣 **Webpack 會移除未使用的代碼，有助於減少最終打包檔案的大小**。

```
{
  "sideEffects": false
}
```

### 2. 列出有副作用的檔案

如果某些檔案（例如 CSS、全局變數等）確實有副作用，可以**明確列出這些檔案或類型，這樣 Webpack 就不會將它們移除**。

```
{
  "sideEffects": [
    "*.css",
    "*.scss",
    "*.sass"
  ]
}
```

### 3. 設定 sideEffects 為 true

有副作用，不進行Tree Shaking，不刪除死碼。

為了保險起見，可以**將 sideEffects 設為 true，這樣 Webpack 會保留所有檔案，避免錯誤地移除任何副作用的代碼**。

```
{
  "sideEffects": true
}
```

* 設定範例

通常放在 package.json 最下面

```
...
},
  "dependencies": {
    "d3": "^7.8.5",
    "docx": "^7.8.2",
    "echarts-wordcloud": "^1.1.3",
    "file-saver": "^2.0.5",
    "js-base64": "^3.7.2",
    "laravel-echo": "^1.10.0",
    "qrcode.vue": "^1.7.0",
    "socket.io-client": "^4.1.1",
    "vue-clickaway": "^2.2.2",
    "vue-infinite-scroll": "^2.0.2",
    "xlsx": "^0.18.5"
  },
  "sideEffects": true
}
```

***

**P.S  在生產模式下，Webpack 會移除未使用的代碼 (Tree Shaking)。如果某些變數、方法沒有被明確引用，可能會被誤刪。**


| 功能特性     | npm run dev                        | npm run prod                              |
|--------------|------------------------------------|-------------------------------------------|
| 環境模式     | 開發模式 (development)             | 生產模式 (production)                     |
| 目標用途     | 方便開發與偵錯，構建速度快        | 最終部署到正式環境，最佳化性能           |
| 代碼優化     | 不進行代碼壓縮、移除 console 等操作 | 代碼會經過壓縮、移除 console、**死碼消除 (Tree Shaking)** |
| Source Map   | 生成完整的 .map 檔案，方便除錯    | 預設不生成，提升加載速度                 |
| 構建速度     | 快速 (不進行過多優化，適合頻繁開發) | 較慢 (執行最佳化流程，產生最小檔案)      |
| 檔案大小     | 檔案較大，包含未壓縮的程式碼      | 檔案較小，經過壓縮與最佳化              |
| 性能警告     | 不會檢查資源大小                  | 會有資源大小警告，提醒潛在的性能問題    |
