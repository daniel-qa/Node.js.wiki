# vue通訊

使用API进行网站间通信是一种常见的方法，尤其是在前后端分离的应用程序中。下面是在Vue.js中使用API进行通信的基本步骤：

1. **创建API端点**：

如果你控制网站的后端，你需要创建一个API端点来处理前端发送的请求，并返回相应的数据。这可以是一个 **RESTful API** 或 **GraphQL API**等。

2. **在Vue.js应用程序中发送请求**：

在Vue.js应用程序中，你可以使用内置的 **fetch API** 或像 **Axios** 这样的第三方库来发送HTTP请求到你的API端点。

例如，使用 Axios 发送GET请求的示例：

```
import axios from 'axios';

// 发送GET请求
axios.get('https://api.example.com/data')
  .then(response => {
    console.log(response.data);
  })
  .catch(error => {
    console.error('Error fetching data:', error);
  });
```

这将向 https://api.example.com/data 发送一个GET请求，并在收到响应时打印数据到控制台。

3. **处理响应**：

在接收到API响应后，你可以在Vue.js应用程序中处理数据。你可以将数据存储在组件的数据属性中，或者在页面上渲染数据。

**例如，将数据存储在Vue组件的数据属性中**：

```
export default {
  data() {
    return {
      responseData: null
    };
  },
  mounted() {
    axios.get('https://api.example.com/data')
      .then(response => {
        this.responseData = response.data;
      })
      .catch(error => {
        console.error('Error fetching data:', error);
      });
  }
};
```
然后，在模板中使用 **responseData** 来渲染数据。

4. 可选：**处理身份验证**：

如果你的API需要身份验证，你可能需要在请求中包含身份验证标头或使用认证令牌。例如，在Axios中设置身份验证标头的方法：
```
axios.get('https://api.example.com/data', {
  headers: {
    'Authorization': 'Bearer YOUR_AUTH_TOKEN'
  }
});
```
请确保在生产环境中保护好认证令牌，以防止恶意访问。


***

* EX:

```
http response 拦截器
axios.interceptors.response.use(
  response => {
    if (response.data.errCode == 2) {
      router.push({
        path: "/login",
        querry: { redirect: router.currentRoute.fullPath }//从哪个页面跳转
      })
    }
    return response;
  },
  error => {
    if (401 === error.response.status) {
      // localStorage.clear();
      window.location.href = window.location.origin;
      //alert("登录状态已过期！请重新登录！");
    } else if (500 === error.response.status) {
      //alert("服务器错误！");
    } else {
      return Promise.reject(error);
    }
  }
)
```

* EX2:

```
import axios from 'axios';

// 添加请求拦截器
axios.interceptors.request.use(function (config) {
    // 在发送请求之前做些什么
    // 例如，添加公共的请求头
    config.headers['Authorization'] = 'Bearer YOUR_ACCESS_TOKEN';
    return config;
  }, function (error) {
    // 对请求错误做些什么
    return Promise.reject(error);
});

// 发送请求
axios.get('https://api.example.com/data')
  .then(response => {
    console.log(response.data);
  })
  .catch(error => {
    console.error('Error fetching data:', error);
  });

```



***
# 常見方法

在Vue.js中，可以使用不同的方法进行网站间的通信，主要取决于这两个网站之间的关系和需求。以下是一些常见的方法：

- 跨域通信：

如果两个网站位于不同的域上（例如，一个在example.com，另一个在anotherexample.com），则需要处理跨域通信。可以通过使用CORS（跨源资源共享）来解决这个问题，确保服务器端允许跨域请求。

- 消息传递：

可以使用浏览器提供的原生API，如window.postMessage()，在两个网站之间发送消息。这种方法需要在两个网站中编写相应的JavaScript代码来监听和处理消息。
使用 **WebSocket**：

- WebSocket提供了双向通信的能力，可以在两个网站之间实时传输数据。你可以在Vue.js应用中使用WebSocket库（如Socket.io）来实现这种通信方式。

- 共享状态管理：

如果两个网站之间需要共享一些状态或数据，可以使用状态管理库，如Vuex。将需要共享的状态存储在一个中心位置，两个网站都可以访问和修改这些状态。

- 使用API：

如果两个网站之间有一个可以访问的共享API，可以通过API调用来进行通信。例如，一个网站可以向另一个网站的API发送请求，以获取或提交数据。

- 引入第三方库或服务：

有时候，你可能需要引入第三方库或服务来实现特定的通信需求。例如，使用Firebase提供的实时数据库来进行实时数据同步。

选择哪种方法取决于你的具体需求和技术栈，以及两个网站之间的关系和限制。