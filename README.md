# Foreign Trade Customer Tracker

> Solarthon 外贸客户追踪系统 — 从 Excel 客户盘点表到可视化 CRM 仪表盘。

**Live Site**: [https://yuzhixuan191-glitch.github.io/trade-customer-tracker/](https://yuzhixuan191-glitch.github.io/trade-customer-tracker/)

---

## About

This project converts an Excel-based customer tracking sheet (Andy-客户盘点表) into an interactive web-based CRM dashboard. It covers 58 customers across 20+ countries, primarily in the African and Southeast Asian solar/new energy markets.

本项目将 Excel 客户盘点表转化为交互式 Web CRM 仪表盘，覆盖 58 位客户，横跨 20 多个国家，主要面向非洲和东南亚的太阳能/新能源市场。

---

## Features

### Dashboard
- **Stats bar** — Total customers, country count, per-status breakdown with color-coded indicators
- **Real-time filtering** — Search by name/company/country, filter by status/source/country via dropdowns
- **Sortable table** — Click column headers to sort ascending/descending

### Customer Detail
- Click any row to open a detailed modal with full customer profile
- Follow-up history with date highlights
- Contact info, company details, product interests

### Data Visualization
- **Country Distribution** — Horizontal bar chart showing customer concentration by country
- **Price Comparison** — Multi-brand price tables (Solarthon, Techfine, SRNE, MUST, TOP ONE POWER)

### Privacy Protection
- Customers with status **已成交** (closed deals) have their contact information (email, phone, website) **hidden** — displayed as `***已成交客户信息隐藏***`
- This applies to: Venuste (Rwanda), Daniel (Rwanda), Edward (Ghana)

---

## Customer Status Categories

| Status | Color | Description |
|--------|-------|-------------|
| 已成交 | Green | Deal closed, order placed |
| 重点跟进 | Teal | Key accounts, high priority |
| 跟进中 | Blue | Active follow-up in progress |
| 潜在 | Purple | Potential leads |
| 广交会 | Orange | Canton Fair contacts |
| 失联 | Red | Lost contact |
| 埃塞项目 | Yellow | Ethiopia project specific |

---

## Data Source

- **Original file**: `Andy-客户盘点表(Gode).xls`
- **Sheets parsed**: 埃塞项目, 营销, 潜在跟进, 重点客户, 广交会, 业绩预测
- **Additional data**: 价格对比 (5 brands), 非洲市场开发 (strategy notes)

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Pure HTML/CSS/JS, zero dependencies |
| Design | Dark theme CRM dashboard |
| Fonts | IBM Plex Sans + IBM Plex Mono + Noto Sans SC |
| Data | JSON embedded in HTML |
| Hosting | GitHub Pages |

---

## Run Locally

```bash
git clone https://github.com/yuzhixuan191-glitch/trade-customer-tracker.git
cd trade-customer-tracker
python3 -m http.server 8080
# Visit http://localhost:8080
```

---

## License

Private business data. For internal use only.

*Built with AI-human collaboration.*
