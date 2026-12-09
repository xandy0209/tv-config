# Luna TV 配置编辑器

单页 JSON 配置编辑器，直接读写本仓库的 `LunaTV-config.json`。

| 文件 | 说明 |
| --- | --- |
| `index.html` | 页面结构 |
| `script.js` | 编辑器、GitHub API 读写、文件操作 |
| `style.css` | 样式（深色 / 浅色 / 高对比度三套主题） |

---

## 功能

**编辑**
- Monaco Editor 编辑体验：语法高亮、代码折叠、查找替换
- 实时 JSON 格式校验，错误提示中文
- 一键格式化 / 压缩
- 树状视图与格式化预览

**GitHub 集成**
- 通过 GitHub API 直接加载与保存 `xandy0209/tv-config` 仓库的 `LunaTV-config.json`
- 保存时自动生成提交信息
- 目标仓库与文件路径在 `script.js` 的 `GITHUB_CONFIG` 中配置

**文件操作**
- 上传本地 JSON、下载编辑后的文件
- 全屏模式

---

## 使用

### 1. 获取 GitHub Token

1. 打开 [GitHub → Settings → Personal access tokens](https://github.com/settings/tokens)
2. **Generate new token (classic)**
3. 勾选 `repo` 权限
4. 复制生成的 Token

### 2. 使用

1. 本地打开 `index.html`
2. 在输入框填入 Token
3. 点「加载配置」→ 编辑 → 点「保存配置」或 `Ctrl+S`

> Token 仅保存在当前页面内存中，刷新页面即清除，不写入浏览器存储。

---

## 快捷键

| 快捷键 | 功能 |
| --- | --- |
| `Ctrl+S` | 保存到 GitHub |
| `Ctrl+O` | 从 GitHub 加载 |
| `Ctrl+U` | 上传本地文件 |
| `Ctrl+D` | 下载当前配置 |
| `Ctrl+F` | 查找 |
| `Ctrl+Shift+C` | 复制内容 |
| `F11` | 全屏 |

---

## 兼容性

Chrome 80+ / Firefox 75+ / Safari 13+ / Edge 80+

Monaco Editor 由 CDN 加载，首次打开需能访问 `cdn.jsdelivr.net`。

---

## 许可证

MIT License
