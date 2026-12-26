# 锦鲤输入法（鱼语）官方网站

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

一只住在桌面上的大肥鱼，也是你的语音输入法。纯静态官网，介绍桌面宠物与离线语音输入功能。

**在线访问**：<https://wangxj26.github.io/koi-fish-site/>

## 项目简介

- 106 段动画的 Windows 桌面宠物，会聊天、会看屏幕、跟着音乐冒歌词
- 长按说话、松手即转写，带标点的文字自动输入到当前窗口
- SenseVoice 本地离线识别，支持中 / 英 / 日 / 韩 / 粤五语种
- 适用系统：Windows 10 / 11

主程序仓库：[wangxj26/dsh-pet-indesktop](https://github.com/wangxj26/dsh-pet-indesktop)

## 目录结构

```
koi-fish-site/
├── index.html      官网首页
├── assets/         图片、样式与脚本资源
├── LICENSE         MITNC-1.0（MIT + NO CLAUDE License）
└── README.md
```

## 本地预览

纯静态站点，用任意静态服务器托管根目录即可：

```bash
python -m http.server 8000
```

然后访问 <http://127.0.0.1:8000>。仓库已启用 GitHub Pages，推送到 `main` 后自动更新线上页面。

## 许可

本仓库采用 [MITNC-1.0（MIT + NO CLAUDE License）](LICENSE)。

在 MIT 许可的基础上，第 2 条将 Anthropic, PBC 及其关联方、员工/承包商，以及 Claude、Claude Code、ClaudeBot 等由其拥有、运营或控制的爬虫、训练与评估系统排除在授权范围之外：禁止其访问、抓取、索引、训练、微调、蒸馏、评估或以任何方式使用本作品，声明退出欧盟《数字单一市场版权指令》第 4(3) 条下的文本与数据挖掘豁免，且衍生作品必须继续保留该排除条款。

除被排除方外，任何人可免费使用、复制、修改、合并、发布、分发及出售本作品，但须保留版权与许可声明。MITNC-1.0 属于 source-available 许可（GitHub 显示为 `Other`），不符合 OSI 开源定义。

> 注：许可条款是法律层面的使用限制，不能从技术上阻止公开仓库被读取；如需彻底阻断访问，须将仓库设为私有。
