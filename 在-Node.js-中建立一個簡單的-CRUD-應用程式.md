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

## 第 5 步：定義資料模型

Item在以下位置建立模型models/item.js：

```
// models/item.js
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const ItemSchema = new Schema({
    name: {
        type: String,
        required: true
    },
    description: {
        type: String,
        required: true
    }
});

module.exports = mongoose.model('Item', ItemSchema);
```

## 步驟6：為CRUD操作建立路由

建立routes/item.js用於處理與專案相關的路線：

```
// routes/item.js
const express = require('express');
const router = express.Router();
const Item = require('../models/item');

// Create an item
router.post('/', async (req, res) => {
    const newItem = new Item({
        name: req.body.name,
        description: req.body.description
    });
    try {
        const item = await newItem.save();
        res.json(item);
    } catch (err) {
        res.status(500).json({ message: err.message });
    }
});

// Read all items
router.get('/', async (req, res) => {
    try {
        const items = await Item.find();
        res.json(items);
    } catch (err) {
        res.status(500).json({ message: err.message });
    }
});

// Update an item
router.put('/:id', async (req, res) => {
    try {
        const item = await Item.findById(req.params.id);
        if (!item) return res.status(404).json({ message: 'Item not found' });

        item.name = req.body.name;
        item.description = req.body.description;

        const updatedItem = await item.save();
        res.json(updatedItem);
    } catch (err) {
        res.status(500).json({ message: err.message });
    }
});

// Delete an item
router.delete('/:id', async (req, res) => {
    try {
        const item = await Item.findById(req.params.id);
        if (!item) return res.status(404).json({ message: 'Item not found' });

        await item.remove();
        res.json({ message: 'Item deleted' });
    } catch (err) {
        res.status(500).json({ message: err.message });
    }
});

module.exports = router;
```

## 第 7 步：設定 Express 伺服器

建立主應用程式檔案app.js：

```
// app.js
const express = require('express');
const mongoose = require('mongoose');
const bodyParser = require('body-parser');
const cors = require('cors');
const config = require('./config');

const app = express();

// Middleware
app.use(bodyParser.json());
app.use(cors());

// MongoDB connection
mongoose.connect(config.mongoURI, { useNewUrlParser: true, useUnifiedTopology: true })
    .then(() => console.log('MongoDB connected...'))
    .catch(err => console.log(err));

// Routes
app.use('/api/items', require('./routes/item'));

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Server started on port ${PORT}`));
```

## 第 8 步：運行應用程式

確保 MongoDB 正在運行並啟動您的應用程式：

```
node app.js
```
您的 CRUD 應用程式現在應該已啟動並正在運行！您可以使用 Postman 或 curl 等工具測試 API 端點：

* 建立一個項目：POST /api/items帶有 JSON 正文{ "name": "Item Name", "description": "Item Description" }

* 閱讀所有項目：GET /api/items

* 更新項目：PUT /api/items/:id使用 JSON 正文{ "name": "Updated Name", "description": "Updated Description" }

* 刪除一個項目：DELETE /api/items/:id

此範例為 Node.js 中的 CRUD 應用程式提供了基本框架。您可以根據需要使用更多功能和強大的錯誤處理來進一步擴展它。快樂編碼！ 🚀🔨🤖🔧












***
# 參考


* https://www.runoob.com/mongodb/mongodb-window-install.html