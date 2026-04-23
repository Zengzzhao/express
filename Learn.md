# 文件结构

```
index.js          → 入口
lib/
  express.js      → 工厂函数，组装整个框架
  application.js  → app 对象原型，核心逻辑
  request.js      → req 对象原型，扩展 Node 原生 IncomingMessage
  response.js     → res 对象原型，扩展 Node 原生 ServerResponse
  utils.js        → 工具函数（ETag、query parser、mime 等）
  view.js         → 模板引擎封装
```



### 二、推荐阅读顺序

**第一步：`index.js` → `lib/express.js`**  
搞清楚 `createApplication()` 是怎么组装出 `app` 的——它本质上是一个函数，然后把 `EventEmitter.prototype` 和 `application.js` 的方法 **mixin** 进去。

```javascript
// lib/express.js 核心逻辑
var app = function(req, res, next) { app.handle(req, res, next); };
mixin(app, EventEmitter.prototype, false);
mixin(app, proto, false);  // proto = application.js 导出的对象
app.request = Object.create(req, { app: ... });
app.response = Object.create(res, { app: ... });
app.init();
```

**第二步：`lib/application.js`**  
理解 app 的生命周期：
- `app.init()` → 初始化 settings、懒加载 Router
- `app.defaultConfiguration()` → 设置默认配置（env、etag、trust proxy 等）
- `app.handle()` → **所有请求的入口**，设置原型链后转给 `this.router.handle()`
- `app.use()` / `app.route()` → 中间件注册（代理给外部 `router` 包）
- `app.listen()` → `http.createServer(this)` 启动服务器

**第三步：`lib/request.js` + `lib/response.js`**  
这两个文件是对 Node 原生 `http.IncomingMessage` / `http.ServerResponse` 的**原型扩展**，用 `Object.create()` 继承原生对象。重点看：
- `req`：`query`、`ip`、`hostname`、`fresh` 等 getter（用 `Object.defineProperty` 定义）
- `res`：`send()`、`json()`、`render()`、`redirect()`、`sendFile()` 等方法

**第四步：`lib/view.js`**  
模板引擎封装。`View` 构造函数负责查找视图文件路径，`View.prototype.render()` 调用引擎渲染。

**第五步：`lib/utils.js`**  
工具函数，按需查阅即可。重点是 `compileETag`、`compileQueryParser`、`compileTrust`——这三个函数把 app 配置项编译成函数。

---

### 三、核心架构设计

```
require('express')()
       ↓
  createApplication()
       ↓
  app (Function) ← mixin ← EventEmitter + application.js
  app.request    ← Object.create(req)    ← Node IncomingMessage
  app.response   ← Object.create(res)    ← Node ServerResponse
       ↓
  HTTP 请求进来
       ↓
  app(req, res, next)  →  app.handle()
       ↓
  Object.setPrototypeOf(req, app.request)  ← req 获得 Express 扩展
  Object.setPrototypeOf(res, app.response) ← res 获得 Express 扩展
       ↓
  this.router.handle(req, res, done)  ← 转给外部 `router` 包处理
```

**关键设计点**：Express 本身不实现 Router，从 v5 开始 Router 被彻底抽到了独立的 [`router`](https://github.com/pillarjs/router) npm 包中。

---

### 五、一个请求的完整流程

```
1. http.createServer(app) 收到请求
2. app(req, res)  →  app.handle(req, res)
3. 设置 X-Powered-By 头
4. req.res = res, res.req = req  (互相引用)
5. setPrototypeOf(req, app.request)  (req 获得 Express 扩展方法)
6. setPrototypeOf(res, app.response) (res 获得 Express 扩展方法)
7. router.handle(req, res, finalhandler)
8. 依次执行注册的中间件/路由
9. 某个中间件调用 res.send()/res.json() 结束响应
```

最重要的一点：**Express 的 `req`/`res` 扩展是通过原型链动态注入的**，每次请求来临时才 `setPrototypeOf`，这是它能支持子 app（`app.use('/sub', subApp)`）同时保持各自 `req/res` 原型隔离的核心机制。



