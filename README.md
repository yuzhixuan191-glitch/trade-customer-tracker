# Solarthon CRM · 外贸客户管理系统

> 🚀 专为外贸团队打造的轻量级客户关系管理系统  
> 看板 · 管道分析 · 跟进时间线 · CSV 导入导出 · 明暗主题

**🌐 在线访问**: [yuzhixuan191-glitch.github.io/trade-customer-tracker](https://yuzhixuan191-glitch.github.io/trade-customer-tracker/)

---

## ✨ 功能特性

| 功能 | 说明 |
|------|------|
| 📋 **客户列表** | 可搜索、排序、按状态/国家筛选的数据表格 |
| 🎯 **销售看板** | 6 阶段 Kanban 看板（潜在→初步接触→报价中→谈判中→已成交→已丢单） |
| 📊 **管道分析** | 销售管道可视化 + 客户地区分布图 |
| 📅 **跟进日程** | 全客户跟进记录时间线，支持添加新跟进 |
| 📝 **客户详情** | 侧边栏查看完整信息，一键切换销售阶段 |
| ➕ **增删改查** | 完整的客户 CRUD 操作 |
| 💾 **本地存储** | 数据保存在浏览器 LocalStorage，无需后端 |
| 📥 **CSV 导入/导出** | 支持 UTF-8 CSV 批量导入和导出 |
| 🌓 **明暗主题** | 一键切换 Light / Dark 模式 |
| ⌨️ **键盘快捷键** | `Ctrl+K` 搜索, `Ctrl+N` 新增, `Esc` 关闭面板 |

---

## 🚀 快速开始

```bash
git clone https://github.com/yuzhixuan191-glitch/trade-customer-tracker.git
cd trade-customer-tracker
# 直接在浏览器打开 index.html 即可使用
```

无需任何构建工具、框架或后端服务——纯静态 HTML 文件。

---

## 🏗️ 技术栈

- **纯 HTML5 + CSS3 + Vanilla JS** — 零依赖，零构建
- **LocalStorage** — 数据持久化
- **CSS 自定义属性** — 主题系统
- **响应式设计** — 适配桌面和平板

---

## 📸 界面

### 客户列表
可搜索、排序、筛选的表格视图，快速定位客户。

### 销售看板
拖拽式卡片看板，直观管理每个客户的销售阶段。

### 管道分析
柱状图展示各阶段客户数量 + 地区分布统计。

### 跟进时间线
所有客户的跟进记录按时间排列，方便回顾。

---

## 🔄 数据管理

- **导出**: 点击「导出 CSV」下载所有客户数据（含 BOM 头，Excel 友好）
- **导入**: 点击「导入 CSV」上传文件批量添加客户
- **清空**: 在浏览器 DevTools → Application → Local Storage 中删除 `solarthon_crm` 键

---

## 📄 许可

MIT License
