# 🌍 2026年中国公民签证通行地图

交互式世界地图，展示中国护照持有者可免签或落地签入境的国家/地区。

## 功能

- 🗺️ **世界地图可视化**：基于 ECharts + world.js 渲染
- 🟡 **免签国家**（黄色）：含互免签证和单方面免签
- 🔵 **落地签国家**（蓝色）：落地签/电子签
- 🔴 **中国**（红色）：出发地标识
- 📸 **一键导出**：PNG 高清截图，方便分享
- 📱 **响应式设计**：适配桌面和移动端
- 📋 **2026年政策更新备注**：含菲律宾、土耳其等最新政策变化

## 技术栈

- 纯静态 HTML/CSS/JS，零依赖构建
- [ECharts 5.4.3](https://echarts.apache.org/) — 图表渲染
- 世界地图 GeoJSON via CDN

## 本地预览

直接在浏览器中打开 `index.html`，或用任意静态服务器：

```bash
# Python 3
python -m http.server 8080

# Node.js (需安装 serve)
npx serve .
```

## 部署

### Render 静态站点

本项目已配置 `render.yaml`，可直接通过 Render Blueprint 一键部署：

1. 将仓库推送到 GitHub
2. 在 [Render Dashboard](https://dashboard.render.com) 创建 Blueprint
3. 连接此仓库，Render 自动检测 `render.yaml` 配置

或手动创建 Static Site：
- **Build Command**: _(留空)_
- **Publish Directory**: `.`

### 数据来源

免签/落地签国家列表基于 2026 年公开政策整理。政策可能随时变动，出行前请核实官方信息。

## License

MIT
