## 浏览器 `caches`（Cache Storage / Cache API）文档

`caches` 是浏览器提供的 **可编程缓存**入口（返回 `CacheStorage`），用于把一组 **`Request`/`Response`** 以键值对形式持久化存起来，并在需要时由你主动读写、匹配与删除。它最常见的用途是在 **Service Worker** 里配合 `fetch` 拦截实现离线与缓存策略，但在很多浏览器里也可以在页面线程（`window`）直接使用。

### 目录

- [1. `caches` 是什么](#1-caches-是什么)
- [2. 它能做什么](#2-它能做什么)
- [3. 和 HTTP 缓存的区别](#3-和-http-缓存的区别)
- [4. 关键概念与常用 API](#4-关键概念与常用-api)
- [5. 常见用法示例](#5-常见用法示例)
- [6. 关键限制与常见坑](#6-关键限制与常见坑)
- [7. 兼容性与降级方案](#7-兼容性与降级方案)
- [8. 参考资料](#8-参考资料)

### 1. `caches` 是什么

- **`caches`**：`Window` 与 `WorkerGlobalScope` 上的只读属性，返回一个 `CacheStorage` 实例。
- **`CacheStorage`**：类似“缓存命名空间/目录”，包含多个命名 `Cache`（例如 `app-shell-v3`、`images-v1`）。
- **`Cache`**：某个命名缓存本体，内部存储多条 `Request` → `Response` 记录，可 `match / put / delete`。

### 2. 它能做什么

- **离线访问（App Shell）**：预缓存 HTML/CSS/JS/字体/图标等关键资源，离线也能打开页面。
- **性能优化**：对静态资源“命中即返回”，减少网络请求与 TTFB。
- **弱网容错**：网络失败时回退缓存（例如 `NetworkFirst`，失败再 `Cache`）。
- **精细化版本控制**：通过缓存名版本化（`app-v1` → `app-v2`）精确清理旧资源。
- **自定义缓存键与匹配规则**：例如忽略查询参数（`ignoreSearch`）或做“图片只缓存同源”等策略。

### 3. 和 HTTP 缓存的区别

很多人把它和“浏览器缓存”混为一谈，重点差异如下：

- **控制权**：
  - **HTTP 缓存**：由浏览器根据 `Cache-Control/ETag/Expires` 自动管理（你只能通过响应头影响）。
  - **Cache Storage（`caches`）**：完全由你写代码控制，**不会自动过期**、不会自动更新，清理/更新都要你做。
- **作用范围**：
  - **HTTP 缓存**：请求链路上的通用缓存（地址栏/`fetch`/图片等）。
  - **Cache Storage**：JS 可直接读写（尤其 Service Worker 里），常用于“离线/拦截/自定义响应”。
- **可观测与调试**：
  - **HTTP 缓存**：DevTools Network 里看 `from disk cache` / `from memory cache`。
  - **Cache Storage**：DevTools Application/Storage 里看到 Cache Storage 条目（不同浏览器位置略不同）。

### 4. 关键概念与常用 API

#### 4.1 `CacheStorage`（`caches`）

- **`caches.open(cacheName)`**：打开/创建一个命名 `Cache`
- **`caches.match(request, options?)`**：在所有命名缓存里按规则匹配（常用于“全局兜底”）
- **`caches.keys()`**：列出所有缓存名
- **`caches.delete(cacheName)`**：删除某个命名缓存

#### 4.2 `Cache`

- **`cache.add(requestOrUrl)` / `cache.addAll([...])`**：内部会执行 `fetch` 把响应存进缓存（适合预缓存静态资源）
- **`cache.put(request, response)`**：手动写入（你自己 `fetch` 后 `put`）
- **`cache.match(request, options?)`**：在当前缓存内匹配
- **`cache.delete(request, options?)`**：删除某条记录
- **`cache.keys()`**：列出当前缓存里的所有请求键

#### 4.3 匹配选项（最常用的几个）

- **`ignoreSearch`**：忽略 URL 查询参数（例如 `/img.png?v=1` 与 `/img.png?v=2` 视为同一条）
- **`ignoreMethod`**：忽略 HTTP 方法（谨慎用；默认只匹配 GET）
- **`ignoreVary`**：忽略 `Vary` 头（谨慎用；可能导致错误的内容命中）

### 5. 常见用法示例

#### 5.1 页面线程做特性检测 + 简单读写

```js
async function cacheExample() {
  if (!("caches" in window)) return; // 不支持则跳过/降级

  const cache = await caches.open("demo-v1");
  await cache.put("/hello.txt", new Response("hello", { headers: { "content-type": "text/plain" } }));
  const res = await cache.match("/hello.txt");
  console.log(await res.text()); // "hello"
}
```

#### 5.2 Service Worker：安装期预缓存 + 激活期清理旧缓存

```js
// sw.js
const CACHE_NAME = "app-shell-v1";
const PRECACHE_URLS = ["/", "/index.html", "/styles.css", "/app.js"];

self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => cache.addAll(PRECACHE_URLS))
  );
});

self.addEventListener("activate", (event) => {
  event.waitUntil(
    caches.keys().then((names) =>
      Promise.all(
        names
          .filter((n) => n !== CACHE_NAME)
          .map((n) => caches.delete(n))
      )
    )
  );
});
```

#### 5.3 Service Worker：Cache First（适合静态资源）

```js
self.addEventListener("fetch", (event) => {
  const req = event.request;
  if (req.method !== "GET") return;

  event.respondWith(
    caches.match(req).then((cached) => cached || fetch(req))
  );
});
```

#### 5.4 Service Worker：Network First（适合接口数据，失败回退缓存）

```js
const API_CACHE = "api-v1";

self.addEventListener("fetch", (event) => {
  const req = event.request;
  const url = new URL(req.url);
  if (req.method !== "GET") return;
  if (!url.pathname.startsWith("/api/")) return;

  event.respondWith((async () => {
    const cache = await caches.open(API_CACHE);
    try {
      const fresh = await fetch(req);
      cache.put(req, fresh.clone());
      return fresh;
    } catch {
      const cached = await cache.match(req);
      return cached || new Response(JSON.stringify({ error: "offline" }), {
        status: 503,
        headers: { "content-type": "application/json" },
      });
    }
  })());
});
```

### 6. 关键限制与常见坑

- **不会自动过期/更新**：Cache Storage 不像 HTTP 缓存那样自动遵守 `max-age`；你需要：
  - **自己版本化缓存名**（`v1` → `v2`），在 `activate` 删除旧缓存；或
  - **自己维护 TTL**（例如把时间戳写进自定义 header / IndexedDB），定期清理。
- **跨域与 `opaque` 响应**：
  - `no-cors` 请求可能得到 `opaque` 响应（内容不可读），虽然能缓存，但难以校验与更新。
  - 对跨域资源更推荐：服务端正确配置 CORS，并在同源策略允许下缓存可读响应。
- **必须克隆响应**：`Response` body 只能消费一次，`cache.put(req, res.clone())` 是常规写法。
- **不是所有请求都适合缓存**：
  - **不要缓存**：带认证信息的个人数据、一次性 token、敏感接口响应（除非你清楚风险并做隔离）。
  - **谨慎缓存**：依赖 `Cookie`/鉴权头的接口（同一个 URL 不同用户可能返回不同内容）。
- **清理与配额不可控**：
  - 存储受浏览器配额与“驱逐策略”影响，空间紧张时可能被清理。
  - 隐私模式、系统清理、浏览器策略（如某些反跟踪/站点数据分区）也可能导致更激进的清除。
- **匹配规则容易踩坑**：
  - `ignoreSearch: true` 可能导致不同参数返回同一缓存，适合静态指纹参数，不适合业务参数。
  - `ignoreVary: true` 可能让不同语言/压缩格式误命中（除非你很确定）。

### 7. 兼容性与降级方案

#### 7.1 总体结论（工程视角）

- **Chrome / Edge（Chromium）/ Firefox**：现代版本对 Cache Storage 支持稳定，Service Worker 场景成熟。
- **Safari（macOS / iOS）**：现代版本基本可用，但在 **存储清理策略、后台限制、某些边缘行为** 上更需要测试。
- **IE**：不支持 Service Worker，也不支持 Cache Storage（需要完全降级）。

> 实际上线建议：以你的目标用户分布为准，结合 [MDN Browser compatibility data] 与 caniuse 做最终判断。

#### 7.2 安全上下文要求

- Cache Storage 通常要求 **安全上下文（HTTPS）**，`localhost` 例外（开发调试）。

#### 7.3 推荐的特性检测与降级

```js
export function supportsCacheStorage() {
  return typeof window !== "undefined" && "caches" in window;
}

export function supportsServiceWorker() {
  return typeof navigator !== "undefined" && "serviceWorker" in navigator;
}
```

常见降级思路：

- **无 Service Worker**：仍可用 `window.caches` 做“弱离线/资源预取”，但无法拦截页面请求，体验有限。
- **无 Cache Storage**：
  - **优先**：依赖 HTTP 缓存（正确的 `Cache-Control/ETag`）；
  - **其次**：用 IndexedDB 存业务数据（自行实现版本/TTL）；
  - **静态资源离线**：只能提示用户升级浏览器或退化为在线模式。

### 8. 参考资料

- **MDN**
  - `Window.caches`：`https://developer.mozilla.org/zh-CN/docs/Web/API/Window/caches`
  - `CacheStorage`：`https://developer.mozilla.org/zh-CN/docs/Web/API/CacheStorage`
  - `Cache`：`https://developer.mozilla.org/zh-CN/docs/Web/API/Cache`
  - Service Worker API：`https://developer.mozilla.org/zh-CN/docs/Web/API/Service_Worker_API`
- **兼容性查询**
  - caniuse（Cache API）：`https://caniuse.com/?search=Cache%20API`

