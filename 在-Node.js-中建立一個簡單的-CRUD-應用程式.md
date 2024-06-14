# 在 Node.js 中建立一個簡單的 CRUD 應用程式


## 第 1 步：設定項目

首先，為您的專案建立一個新目錄並初始化一個新的 Node.js 專案：

```
mkdir simple-crud-app
cd simple-crud-app
npm init -y
```

## 步驟2：安裝依賴項

安裝所需的軟體包：Express、Mongoose 和其他有用的中間件：

```
npm install express mongoose body-parser cors
```

### 第 3 步：建立專案結構

設定以下目錄結構：

```
simple-crud-app
├── models
│   └── item.js
├── routes
│   └── item.js
├── app.js
└── config.js
```

## 步驟 4：設定 MongoDB 連接

建立config.js用於儲存 MongoDB 連接字串：

```
// config.js
module.exports = {
    mongoURI: 'your_mongodb_connection_string_here'
};
```




***
# 參考


* https://www.runoob.com/mongodb/mongodb-window-install.html