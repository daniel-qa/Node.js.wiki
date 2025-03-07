# npm run build  的錯誤排除

* **如果是團隊裡有人更新套件造成的話**

```
最穩妥的做法就是直接還原最後一次 build 成功的 package.json 和 package-lock.json。
```


**當執行 npm run build 出現錯誤時，可以透過以下方式來排除問題 🔍：**

## 1. 🔥 清除快取 (常見萬用解法)

有時候 npm 的快取會造成奇怪的問題。

### 清除快取

```
npm cache clean --force
```

### 重新安裝套件

```
rm -rf node_modules package-lock.json
npm install
```

## 2. 🧠 查看錯誤訊息細節

執行以下指令來獲得更詳細的錯誤訊息：

```
npm run build -- --verbose
```

這樣可以看到更細的錯誤堆疊，有助於找出是哪個套件出問題。