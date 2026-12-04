# 椰椰工坊 · 项目资料库

基于 GitHub Pages 的静态项目资料站，汇总便利店、中餐厅、前置库、交易与经济、水果店等模组的资料与美术资产对照。

## 功能

- 模组资料与美术资产对照
- 方块物品索引与缩略图
- 版本里程碑、开发计划与笔记
- 建议收集

## 技术栈

- 样式：终末地风格 `endfield.css` + 响应式 `mobile.css`
- 同步与自动化：Python 同步脚本、GitHub Actions 工作流
- 部署：GitHub Pages（`.nojekyll`、`sitemap.xml`、`robots.txt`）

## 目录要点

- `data.js` / `data.json`、`thumbs`：方块物品索引与缩略图
- `milestones.js`、`plan.js`、`notes.js`：版本里程碑、开发计划与笔记
- `suggest.js` / `suggestions.json`：建议收集
- `sync_core.py` / `sync_data.py` / `sync_specs.py` / `sync_suggestions.py`：Python 同步脚本

## 本地预览

直接打开 `index.html`，或使用静态服务器本地预览。

## 说明

公开仓库，纯静态部署。
