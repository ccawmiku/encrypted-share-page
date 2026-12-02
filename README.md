# 浏览器端加密分享页

在浏览器里把短文本加密成可分享的链接。接收者打开链接，输入发送者另行提供的密码，即可读出原文。应用由 HTML、CSS 和原生 JavaScript 组成，可直接部署到静态站点。

## 运行

在仓库根目录启动静态服务器，然后访问 <http://127.0.0.1:8000/>。Web Crypto 需要 HTTPS 或本机回环地址提供的安全上下文。

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

1. 输入最多 1000 个 Unicode 码点的文本并设置密码，生成和复制分享链接。
2. 将链接与密码分别发送。接收者也可以在解密区手动粘贴链接或密文。
3. 输入密码并解密。若剪贴板权限受限，可从结果区手动复制。

## 部署与数据

将 [index.html](./index.html)、[styles.css](./styles.css)、[crypto-core.js](./crypto-core.js) 和 [app.js](./app.js) 放在同一静态站点目录，通过 HTTPS 访问。GitHub Pages 可在仓库的 **Settings → Pages** 中选择 **Deploy from a branch**，发布默认分支根目录。仓库带有 `.nojekyll`，可直接发布原文件。

[crypto-core.js](./crypto-core.js) 使用 PBKDF2-SHA256 派生 AES-256-GCM 密钥，现行格式使用 250,000 次迭代，每次生成随机盐和 IV。[app.js](./app.js) 负责表单与分享链接。密码、原文和明文结果由浏览器处理，应用没有后端、数据库或应用级存储。密文放在 `#payload=…` 片段，浏览器发起 HTTP 请求时会省略片段。浏览历史、剪贴板和接收链接的软件仍可能保留完整链接。应使用难以猜测的密码。

新链接的载荷以 `p2.` 开头。解码器仍接受旧的 Base64URL 载荷，因此升级静态文件后仍可打开旧链接。

## 开发与测试

CI 使用 Node.js 22。浏览器测试使用 Chromium 和 Python 静态服务器。

```bash
npm ci
npm test
npx playwright install chromium
npm run test:e2e
```
