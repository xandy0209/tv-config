# CORSAPI · API 代理与 JSON 订阅器

基于 **Cloudflare Workers** 的中转代理 + JSON 配置前缀替换工具。源码：[`_worker.js`](./_worker.js)

> 完整参数说明、订阅链接与维护方式见 [上级 README](../README.md)。

---

## 功能

**1. 通用 API 代理** — `?url=` 转发任意 API 请求，绕过 CORS 与访问限制

```
https://tv.xandy.dpdns.org/?url=https://ikunzyapi.com/api.php/provide/vod/
```

**2. JSON 订阅转换** — `?format=` 控制输出格式，`?source=` 选择配置源

| 参数 | 取值 | 说明 |
| --- | --- | --- |
| `format` | `0` / `raw` | 原始 JSON |
| | `1` / `proxy` | JSON，`api` 字段替换为代理前缀 |
| | `2` / `base58` | 原始 JSON 的 Base58 编码 |
| | `3` / `proxy-base58` | 代理前缀 JSON 的 Base58 编码 |
| `source` | `jin18` / `jingjian` / `full` | 配置源，默认 `full` |
| `prefix` | 任意代理地址 | 自定义前缀，仅 `format=1` / `3` 生效 |

```
# 代理前缀 JSON
https://tv.xandy.dpdns.org/?format=1&source=jin18

# 代理 Base58 订阅（推荐直接导入 App）
https://tv.xandy.dpdns.org/?format=3&source=full
```

**3. 动态示例生成** — 首页 HTML 按当前域名自动生成示例链接，无需手动改

**4. 防护与限制** — 防自环检测、仅允许 http(s)、9 秒超时、完整 CORS 响应头；Workers 免费版每日 10 万次请求

---

## 部署

源码为单文件 Worker，部署时把 `_worker.js` 全部内容贴进 Cloudflare Workers 在线编辑器，保存并部署即可。

### KV 缓存（可选）

配置源缓存 1800 秒，未绑 KV 时自动跳过缓存、功能不受影响。

绑定时注意：

1. Workers KV 创建命名空间
2. Worker 设置 → Bindings → 添加 KV namespace
3. **变量名填 `KV`**（不是 `CONFIG_KV`）
4. 重新部署

线上实际绑定：`tv-api-proxy-kv`（ID `2b0b1d6a87894260b42a8a87c2093520`）

---

## 配置源地址

`JSON_SOURCES` 指向本仓库 raw 地址，改动后需重新部署：

```javascript
const JSON_SOURCES = {
  'jin18': 'https://raw.githubusercontent.com/xandy0209/tv-config/refs/heads/main/jin18.json',
  'jingjian': 'https://raw.githubusercontent.com/xandy0209/tv-config/refs/heads/main/jingjian.json',
  'full': 'https://raw.githubusercontent.com/xandy0209/tv-config/refs/heads/main/LunaTV-config.json'
}
```

---

## 常见问题

**Q: 配置源多久更新一次？**
源配置由 Actions 每日自动检测更新；代理侧 KV 缓存 1800 秒，客户端建议 30 分钟以上刷新一次。

**Q: 返回 502 怎么处理？**
多为目标 API 超时或不可达。核对目标 URL，必要时调大 `_worker.js` 中 `setTimeout(..., 9000)` 的数值。

**Q: 能绑自定义域名吗？**
已绑定 `tv.xandy.dpdns.org`（Worker `tv-api-proxy`）。Worker 设置 → Triggers → Custom Domains 可查看。`workers.dev` 地址同时保留，代理前缀按请求域名动态生成。

---

## 许可证

MIT License - 自由使用、修改和分发
