# Service Worker 完整指南

## 目录

- [什么是 Service Worker](#什么是-service-worker)
- [核心特性](#核心特性)
- [生命周期](#生命周期)
- [基础使用](#基础使用)
- [缓存策略](#缓存策略)
- [高级功能](#高级功能)
- [最佳实践](#最佳实践)
- [常见问题](#常见问题)

## 什么是 Service Worker

Service Worker 是一种运行在浏览器后台的 JavaScript 脚本，独立于网页运行，为 Web 应用提供了许多强大的功能。

### 主要特点

- **独立线程**：运行在单独的全局上下文中，不会阻塞主线程
- **事件驱动**：基于事件响应，非持续运行
- **必须 HTTPS**：出于安全考虑，仅在 HTTPS 环境下工作（localhost 除外）
- **无 DOM 访问**：不能直接操作页面 DOM
- **可编程的网络代理**：能够拦截和处理网络请求
- **持久化缓存**：可以使用 Cache API 进行离线缓存

### 应用场景

- 离线访问
- 后台同步
- 推送通知
- 性能优化
- 资源缓存管理
- 网络请求拦截和修改

## 核心特性

### 1. 离线功能

通过缓存关键资源，即使在离线状态下也能访问应用。

### 2. 后台同步

在网络恢复时自动同步数据，无需用户手动操作。

### 3. 推送通知

接收服务器推送的消息，即使用户未打开网页。

### 4. 性能提升

- 预缓存资源
- 快速响应请求
- 减少服务器负载

## 生命周期

Service Worker 有明确的生命周期，独立于网页：

### 1. 注册（Register）

```javascript
if ("serviceWorker" in navigator) {
  window.addEventListener("load", () => {
    navigator.serviceWorker
      .register("/sw.js")
      .then((registration) => {
        console.log("SW 注册成功：", registration.scope);
      })
      .catch((error) => {
        console.log("SW 注册失败：", error);
      });
  });
}
```

### 2. 安装（Install）

```javascript
// sw.js
const CACHE_NAME = "my-cache-v1";
const urlsToCache = [
  "/",
  "/styles/main.css",
  "/scripts/main.js",
  "/images/logo.png",
];

self.addEventListener("install", (event) => {
  console.log("Service Worker 安装中...");

  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      console.log("缓存已打开");
      return cache.addAll(urlsToCache);
    })
  );

  // 强制跳过等待，立即激活
  // self.skipWaiting();
});
```

### 3. 激活（Activate）

```javascript
self.addEventListener("activate", (event) => {
  console.log("Service Worker 激活中...");

  const cacheWhitelist = [CACHE_NAME];

  event.waitUntil(
    caches.keys().then((cacheNames) => {
      return Promise.all(
        cacheNames.map((cacheName) => {
          if (!cacheWhitelist.includes(cacheName)) {
            console.log("删除旧缓存：", cacheName);
            return caches.delete(cacheName);
          }
        })
      );
    })
  );

  // 立即控制所有页面
  // return self.clients.claim();
});
```

### 4. 使用（Fetch）

```javascript
self.addEventListener("fetch", (event) => {
  event.respondWith(
    caches.match(event.request).then((response) => {
      // 缓存命中，返回缓存的资源
      if (response) {
        return response;
      }
      // 缓存未命中，发起网络请求
      return fetch(event.request);
    })
  );
});
```

### 生命周期流程图

```
注册 → 下载 → 安装 → 激活 → 空闲 → 终止
         ↑                ↓
         └────── 更新 ←───┘
```

## 基础使用

### 完整示例

#### index.html

```html
<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <title>Service Worker 示例</title>
  </head>
  <body>
    <h1>Service Worker 演示</h1>
    <div id="status"></div>

    <script>
      const statusDiv = document.getElementById("status");

      if ("serviceWorker" in navigator) {
        navigator.serviceWorker
          .register("/sw.js")
          .then((registration) => {
            statusDiv.textContent = "Service Worker 注册成功！";

            // 监听更新
            registration.addEventListener("updatefound", () => {
              const newWorker = registration.installing;
              newWorker.addEventListener("statechange", () => {
                if (
                  newWorker.state === "installed" &&
                  navigator.serviceWorker.controller
                ) {
                  // 新版本可用
                  if (confirm("发现新版本，是否刷新页面？")) {
                    window.location.reload();
                  }
                }
              });
            });
          })
          .catch((error) => {
            statusDiv.textContent = "Service Worker 注册失败：" + error;
          });
      } else {
        statusDiv.textContent = "浏览器不支持 Service Worker";
      }
    </script>
  </body>
</html>
```

#### sw.js

```javascript
const CACHE_VERSION = "v1.0.0";
const CACHE_NAME = `my-app-${CACHE_VERSION}`;

const STATIC_ASSETS = [
  "/",
  "/index.html",
  "/styles/main.css",
  "/scripts/main.js",
  "/offline.html",
];

// 安装事件
self.addEventListener("install", (event) => {
  console.log("[SW] 安装中...");

  event.waitUntil(
    caches
      .open(CACHE_NAME)
      .then((cache) => cache.addAll(STATIC_ASSETS))
      .then(() => self.skipWaiting())
  );
});

// 激活事件
self.addEventListener("activate", (event) => {
  console.log("[SW] 激活中...");

  event.waitUntil(
    caches
      .keys()
      .then((cacheNames) => {
        return Promise.all(
          cacheNames
            .filter((name) => name !== CACHE_NAME)
            .map((name) => caches.delete(name))
        );
      })
      .then(() => self.clients.claim())
  );
});

// 拦截请求
self.addEventListener("fetch", (event) => {
  event.respondWith(
    caches.match(event.request).then((cachedResponse) => {
      if (cachedResponse) {
        return cachedResponse;
      }

      return fetch(event.request).catch(() => caches.match("/offline.html"));
    })
  );
});
```

## 缓存策略

### 1. Cache First（缓存优先）

优先使用缓存，适合静态资源。

```javascript
self.addEventListener("fetch", (event) => {
  event.respondWith(
    caches
      .match(event.request)
      .then((response) => response || fetch(event.request))
  );
});
```

### 2. Network First（网络优先）

优先使用网络，适合动态内容。

```javascript
self.addEventListener("fetch", (event) => {
  event.respondWith(
    fetch(event.request)
      .then((response) => {
        // 更新缓存
        const responseClone = response.clone();
        caches.open(CACHE_NAME).then((cache) => {
          cache.put(event.request, responseClone);
        });
        return response;
      })
      .catch(() => caches.match(event.request))
  );
});
```

### 3. Stale While Revalidate（后台更新）

返回缓存的同时更新缓存，平衡速度和新鲜度。

```javascript
self.addEventListener("fetch", (event) => {
  event.respondWith(
    caches.match(event.request).then((cachedResponse) => {
      const fetchPromise = fetch(event.request).then((networkResponse) => {
        caches.open(CACHE_NAME).then((cache) => {
          cache.put(event.request, networkResponse.clone());
        });
        return networkResponse;
      });

      return cachedResponse || fetchPromise;
    })
  );
});
```

### 4. Network Only（仅网络）

总是从网络获取，不使用缓存。

```javascript
self.addEventListener("fetch", (event) => {
  event.respondWith(fetch(event.request));
});
```

### 5. Cache Only（仅缓存）

只使用缓存，适合已预缓存的资源。

```javascript
self.addEventListener("fetch", (event) => {
  event.respondWith(caches.match(event.request));
});
```

### 策略选择示例

```javascript
self.addEventListener("fetch", (event) => {
  const { request } = event;
  const url = new URL(request.url);

  // API 请求 - 网络优先
  if (url.pathname.startsWith("/api/")) {
    event.respondWith(networkFirst(request));
  }
  // 图片 - 缓存优先
  else if (request.destination === "image") {
    event.respondWith(cacheFirst(request));
  }
  // 页面 - 后台更新
  else if (request.destination === "document") {
    event.respondWith(staleWhileRevalidate(request));
  }
  // 其他 - 网络优先
  else {
    event.respondWith(networkFirst(request));
  }
});

function cacheFirst(request) {
  return caches.match(request).then((response) => response || fetch(request));
}

function networkFirst(request) {
  return fetch(request)
    .then((response) => {
      const clone = response.clone();
      caches.open(CACHE_NAME).then((cache) => cache.put(request, clone));
      return response;
    })
    .catch(() => caches.match(request));
}

function staleWhileRevalidate(request) {
  return caches.match(request).then((cachedResponse) => {
    const fetchPromise = fetch(request).then((networkResponse) => {
      caches.open(CACHE_NAME).then((cache) => {
        cache.put(request, networkResponse.clone());
      });
      return networkResponse;
    });
    return cachedResponse || fetchPromise;
  });
}
```

## 高级功能

### 1. 后台同步（Background Sync）

```javascript
// 注册后台同步
navigator.serviceWorker.ready.then((registration) => {
  return registration.sync.register("sync-messages");
});

// Service Worker 中处理
self.addEventListener("sync", (event) => {
  if (event.tag === "sync-messages") {
    event.waitUntil(
      sendMessages()
        .then(() => console.log("消息同步成功"))
        .catch(() => console.log("消息同步失败"))
    );
  }
});

function sendMessages() {
  return getMessagesFromDB().then((messages) => {
    return Promise.all(
      messages.map((msg) =>
        fetch("/api/messages", {
          method: "POST",
          body: JSON.stringify(msg),
        })
      )
    );
  });
}
```

### 2. 推送通知（Push Notifications）

```javascript
// 请求通知权限
Notification.requestPermission().then((permission) => {
  if (permission === "granted") {
    console.log("通知权限已授予");
  }
});

// 订阅推送
navigator.serviceWorker.ready.then((registration) => {
  registration.pushManager
    .subscribe({
      userVisibleOnly: true,
      applicationServerKey: urlBase64ToUint8Array(publicKey),
    })
    .then((subscription) => {
      console.log("推送订阅成功：", subscription);
      // 将订阅信息发送到服务器
    });
});

// Service Worker 中处理推送
self.addEventListener("push", (event) => {
  const data = event.data.json();

  const options = {
    body: data.body,
    icon: "/images/icon.png",
    badge: "/images/badge.png",
    vibrate: [200, 100, 200],
    data: {
      url: data.url,
    },
  };

  event.waitUntil(self.registration.showNotification(data.title, options));
});

// 处理通知点击
self.addEventListener("notificationclick", (event) => {
  event.notification.close();

  event.waitUntil(clients.openWindow(event.notification.data.url));
});
```

### 3. 消息通信

#### 页面向 Service Worker 发送消息

```javascript
// 页面中
navigator.serviceWorker.controller.postMessage({
  type: "CACHE_URLS",
  payload: ["/new-page.html"],
});

// Service Worker 中
self.addEventListener("message", (event) => {
  if (event.data.type === "CACHE_URLS") {
    caches.open(CACHE_NAME).then((cache) => {
      cache.addAll(event.data.payload);
    });
  }
});
```

#### Service Worker 向页面发送消息

```javascript
// Service Worker 中
self.clients.matchAll().then((clients) => {
  clients.forEach((client) => {
    client.postMessage({
      type: "UPDATE_AVAILABLE",
      version: "2.0.0",
    });
  });
});

// 页面中
navigator.serviceWorker.addEventListener("message", (event) => {
  if (event.data.type === "UPDATE_AVAILABLE") {
    console.log("新版本可用：", event.data.version);
  }
});
```

### 4. 预缓存和运行时缓存

```javascript
const PRECACHE = "precache-v1";
const RUNTIME = "runtime-v1";

// 需要预缓存的资源
const PRECACHE_URLS = [
  "/",
  "/index.html",
  "/styles/app.css",
  "/scripts/app.js",
];

// 安装时预缓存
self.addEventListener("install", (event) => {
  event.waitUntil(
    caches
      .open(PRECACHE)
      .then((cache) => cache.addAll(PRECACHE_URLS))
      .then(self.skipWaiting())
  );
});

// 激活时清理
self.addEventListener("activate", (event) => {
  const currentCaches = [PRECACHE, RUNTIME];
  event.waitUntil(
    caches
      .keys()
      .then((cacheNames) => {
        return cacheNames.filter(
          (cacheName) => !currentCaches.includes(cacheName)
        );
      })
      .then((cachesToDelete) => {
        return Promise.all(
          cachesToDelete.map((cacheToDelete) => {
            return caches.delete(cacheToDelete);
          })
        );
      })
      .then(() => self.clients.claim())
  );
});

// Fetch 事件处理
self.addEventListener("fetch", (event) => {
  // 跳过跨域请求
  if (event.request.url.startsWith(self.location.origin)) {
    event.respondWith(
      caches.match(event.request).then((cachedResponse) => {
        if (cachedResponse) {
          return cachedResponse;
        }

        return caches.open(RUNTIME).then((cache) => {
          return fetch(event.request).then((response) => {
            // 只缓存成功的 GET 请求
            if (event.request.method === "GET" && response.status === 200) {
              return cache.put(event.request, response.clone()).then(() => {
                return response;
              });
            }
            return response;
          });
        });
      })
    );
  }
});
```

### 5. 缓存版本管理

```javascript
const VERSION = "1.2.3";
const CACHE_PREFIX = "myapp";
const CACHE_NAME = `${CACHE_PREFIX}-${VERSION}`;

// 智能缓存清理
self.addEventListener("activate", (event) => {
  event.waitUntil(
    caches.keys().then((keys) => {
      return Promise.all(
        keys
          .filter((key) => key.startsWith(CACHE_PREFIX))
          .filter((key) => key !== CACHE_NAME)
          .map((key) => {
            console.log("删除旧缓存：", key);
            return caches.delete(key);
          })
      );
    })
  );
});
```

## 最佳实践

### 1. 版本控制

始终为缓存使用版本号，便于更新管理：

```javascript
const VERSION = "2.1.0";
const CACHE_NAME = `app-cache-v${VERSION}`;
```

### 2. 选择性缓存

不要缓存所有内容，根据需要选择：

```javascript
const CACHEABLE_PATHS = ["/static/", "/images/", "/styles/", "/scripts/"];

self.addEventListener("fetch", (event) => {
  const url = new URL(event.request.url);

  const shouldCache = CACHEABLE_PATHS.some((path) =>
    url.pathname.startsWith(path)
  );

  if (shouldCache) {
    event.respondWith(cacheFirst(event.request));
  }
});
```

### 3. 设置缓存大小限制

```javascript
async function limitCacheSize(cacheName, maxItems) {
  const cache = await caches.open(cacheName);
  const keys = await cache.keys();

  if (keys.length > maxItems) {
    // 删除最旧的条目
    await cache.delete(keys[0]);
    await limitCacheSize(cacheName, maxItems);
  }
}

// 在缓存后调用
self.addEventListener("fetch", (event) => {
  event.respondWith(
    fetch(event.request).then((response) => {
      const clone = response.clone();
      caches.open(CACHE_NAME).then(async (cache) => {
        await cache.put(event.request, clone);
        await limitCacheSize(CACHE_NAME, 50);
      });
      return response;
    })
  );
});
```

### 4. 错误处理

```javascript
self.addEventListener("fetch", (event) => {
  event.respondWith(
    fetch(event.request)
      .then((response) => {
        if (!response || response.status !== 200 || response.type === "error") {
          return response;
        }

        const responseToCache = response.clone();
        caches
          .open(CACHE_NAME)
          .then((cache) => cache.put(event.request, responseToCache));

        return response;
      })
      .catch((error) => {
        console.error("Fetch 失败：", error);
        return caches.match(event.request).then((cachedResponse) => {
          if (cachedResponse) {
            return cachedResponse;
          }
          // 返回离线页面
          return caches.match("/offline.html");
        });
      })
  );
});
```

### 5. 调试技巧

```javascript
const DEBUG = true;

function log(...args) {
  if (DEBUG) {
    console.log("[SW]", ...args);
  }
}

self.addEventListener("install", (event) => {
  log("安装中，版本：", VERSION);
  // ...
});

self.addEventListener("fetch", (event) => {
  log("请求：", event.request.url);
  // ...
});
```

### 6. 更新策略

```javascript
// 主页面
let refreshing = false;

navigator.serviceWorker.addEventListener("controllerchange", () => {
  if (refreshing) return;
  refreshing = true;
  window.location.reload();
});

// Service Worker
self.addEventListener("install", (event) => {
  // 立即跳过等待
  self.skipWaiting();
});

self.addEventListener("activate", (event) => {
  // 立即控制所有页面
  event.waitUntil(self.clients.claim());
});
```

### 7. 安全考虑

```javascript
// 只缓存同源请求
self.addEventListener("fetch", (event) => {
  const url = new URL(event.request.url);

  // 检查是否为同源
  if (url.origin !== location.origin) {
    return; // 不拦截跨域请求
  }

  // 只缓存 GET 请求
  if (event.request.method !== "GET") {
    return;
  }

  event.respondWith(/* 缓存策略 */);
});

// 验证响应
function isValidResponse(response) {
  return response && response.status === 200 && response.type === "basic";
}
```

## 常见问题

### 1. Service Worker 不更新？

**原因**：浏览器缓存了 Service Worker 文件

**解决方案**：

```javascript
// 开发环境禁用缓存
if (process.env.NODE_ENV === "development") {
  navigator.serviceWorker.register("/sw.js", {
    updateViaCache: "none",
  });
}

// 或在服务器配置中禁用 sw.js 缓存
// Cache-Control: no-cache
```

### 2. 如何调试 Service Worker？

- Chrome DevTools → Application → Service Workers
- 查看缓存：Application → Cache Storage
- 模拟离线：Network → Offline
- 强制更新：点击 "Update" 按钮
- 注销：点击 "Unregister" 按钮

### 3. 如何卸载 Service Worker？

```javascript
navigator.serviceWorker.getRegistrations().then((registrations) => {
  registrations.forEach((registration) => {
    registration.unregister();
  });
});

// 清除所有缓存
caches.keys().then((cacheNames) => {
  cacheNames.forEach((cacheName) => {
    caches.delete(cacheName);
  });
});
```

### 4. localhost 以外如何测试？

Service Worker 需要 HTTPS，但 localhost 除外。测试方案：

- 使用 ngrok 等工具创建 HTTPS 隧道
- 使用 GitHub Pages（自动 HTTPS）
- 配置本地 HTTPS 证书

### 5. Service Worker 占用空间太大？

实现缓存清理策略：

```javascript
// 按时间清理
const MAX_AGE = 7 * 24 * 60 * 60 * 1000; // 7天

async function cleanupOldCache() {
  const cache = await caches.open(CACHE_NAME);
  const requests = await cache.keys();

  const now = Date.now();

  for (const request of requests) {
    const response = await cache.match(request);
    const dateHeader = response.headers.get("date");
    const cachedTime = new Date(dateHeader).getTime();

    if (now - cachedTime > MAX_AGE) {
      await cache.delete(request);
    }
  }
}
```

### 6. 如何处理查询参数？

```javascript
self.addEventListener("fetch", (event) => {
  const url = new URL(event.request.url);

  // 忽略查询参数进行缓存匹配
  event.respondWith(
    caches
      .match(event.request, {
        ignoreSearch: true,
      })
      .then((response) => response || fetch(event.request))
  );
});
```

### 7. 如何监听 Service Worker 状态？

```javascript
navigator.serviceWorker.register("/sw.js").then((registration) => {
  registration.addEventListener("updatefound", () => {
    const newWorker = registration.installing;

    newWorker.addEventListener("statechange", () => {
      console.log("SW 状态：", newWorker.state);
      // 状态：installing → installed → activating → activated
    });
  });
});
```

## 工具和库

### Workbox

Google 推出的 Service Worker 工具库，简化开发：

```javascript
// 使用 Workbox
importScripts(
  "https://storage.googleapis.com/workbox-cdn/releases/6.5.4/workbox-sw.js"
);

// 预缓存
workbox.precaching.precacheAndRoute([
  { url: "/index.html", revision: "1" },
  { url: "/styles.css", revision: "2" },
]);

// 路由策略
workbox.routing.registerRoute(
  ({ request }) => request.destination === "image",
  new workbox.strategies.CacheFirst({
    cacheName: "images",
    plugins: [
      new workbox.expiration.ExpirationPlugin({
        maxEntries: 50,
        maxAgeSeconds: 30 * 24 * 60 * 60, // 30天
      }),
    ],
  })
);

workbox.routing.registerRoute(
  ({ url }) => url.pathname.startsWith("/api/"),
  new workbox.strategies.NetworkFirst({
    cacheName: "api",
  })
);
```

## 参考资源

### 官方文档

- [MDN - Service Worker API](https://developer.mozilla.org/zh-CN/docs/Web/API/Service_Worker_API)
- [Google Developers - Service Workers](https://developers.google.com/web/fundamentals/primers/service-workers)
- [W3C Service Workers 规范](https://w3c.github.io/ServiceWorker/)

### 工具

- [Workbox](https://developers.google.com/web/tools/workbox)
- [sw-precache](https://github.com/GoogleChromeLabs/sw-precache)
- [sw-toolbox](https://github.com/GoogleChromeLabs/sw-toolbox)

### 学习资源

- [Service Workers: an Introduction](https://developers.google.com/web/fundamentals/primers/service-workers)
- [The Offline Cookbook](https://web.dev/offline-cookbook/)
- [Progressive Web Apps Training](https://web.dev/learn/pwa/)

---
