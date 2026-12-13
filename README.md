<p align="center"><img src="logo.svg" alt="Zukunft logo" width="160"></p>

# Zukunft

德国留学指南 — 面向中国学生的德国本科留学路径指南：APS、高考直申、DSD、预科、语言考试、大学介绍、费用与签证、信息差月更。

**在线阅读：https://zukunft.us.ci/**

## 结构

- `index.html` — 单文件站点（全部内容与样式）
- `worker.js` — Cloudflare Worker，从 KV（`ZUKUNFT_ASSETS`）伺服静态文件
- `logo.svg` — 站点 Logo（矢量版，页眉与 favicon 使用）

## 部署

站点部署在 Cloudflare Worker + KV 上，自定义域名 `zukunft.us.ci`。更新内容时把新版 `index.html` 上传到 KV 的 `/index.html` 键即可。

## 说明

内容仅供参考，申请要求、费用与时间节点以各大学及官方机构最新公布为准。
