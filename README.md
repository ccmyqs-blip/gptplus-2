# plus 第二套前端

这是第二套 UI 的独立静态站目录。根路径直接打开 `index.html`，适合绑定新域名。

## 文件

- `index.html`：第二套 UI 首页（由原 `site-b.html` 复制而来）
- `site-b.css`：第二套 UI 样式
- `site-b.js`：第二套 UI 交互
- `shell-core.js`：共用查验 / 激活请求逻辑
- `wrangler.jsonc`：Cloudflare Workers 静态资源部署配置

## 后端

当前前端继续调用同一个后端：

```text
https://alias-service.ccmyqs.workers.dev/v1/alias
```

所以第二套 UI 和第一套 UI 共用隐藏页、CDKEY 映射和激活逻辑。

## Cloudflare 推荐部署

1. 把本目录 `F:\Agent\plus` 上传到 GitHub 新仓库，或作为单独项目连接。
2. Cloudflare -> Workers & Pages -> Create application。
3. 选择 GitHub 仓库或 Upload static files。
4. 如果使用 GitHub：
   - Framework preset: `None`
   - Build command: 留空
   - Build output directory: `.`
5. 部署成功后，到项目的 Custom domains / Domains & Routes 绑定新域名。
6. 新域名访问根路径时会直接打开第二套 UI。

## 注意

当前 `site-b.js` 处于测试模式：步骤 1/2/3 暂时开放，方便 UI 测试。正式上线前如果需要强制按流程走，再关闭测试开关。
