# npm run dev 和 npm run prod 的指令差異

**npm run prod（這通常是針對生產環境的構建指令），Webpack 會進行 tree shaking**

前提是你已經正確設定了你的構建配置。

Tree shaking 是一個用來移除未使用代碼的過程，通常發生在生產環境的構建過程中，

**尤其是對於 ES 模塊（ESM）進行處理時**。

**Webpack 和其他構建工具（如 Rollup）會根據靜態分析，去除那些沒有被實際引用的代碼。**

要確保這個過程順利進行，你可以檢查以下幾點：

* **使用 ES6 模塊**：Tree shaking 通常基於 ES6 的 import 和 export 來進行，因此確保你的代碼中使用的是這些語法，**而不是 require 或 module.exports。**

* **設定 mode**: 'production'：Webpack 在生產模式下會自動啟用一些優化，例如壓縮代碼、去除未使用代碼等，這樣 Tree shaking 就會自動生效。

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

**P.S  在生產模式下，Webpack 會移除未使用的代碼 (Tree Shaking)。如果某些變數、方法沒有被明確引用，可能會被誤刪。**