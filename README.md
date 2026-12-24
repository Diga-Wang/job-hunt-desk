# 秋招信息工作台

> 一张为秋招求职设计的个人信息管理面板：单文件 HTML，双击即用，离线可用，数据不出本机。

![license](https://img.shields.io/badge/license-CC--BY--NC--4.0-lightgrey)
![single-file](https://img.shields.io/badge/single--file-HTML-blue)
![offline](https://img.shields.io/badge/offline-ready-brightgreen)
![privacy](https://img.shields.io/badge/privacy-100%25--local-orange)

## 预览

![看板](docs/preview-dashboard.png)

## 特性

- 📊 **可视化看板**：岗位数、待投递、截止临近等 KPI 一目了然
- 📋 **岗位池**：按类别 / 批次 / 截止时间 / 专业匹配筛选，点表头排序，状态流转，备注；宽表格顶部有同步横向滚动条，不用拉到页面底部
- 🎯 **我的资质 + 硬性要求核对**（新增）：填一次你的学历、专业、年限、政治面貌、证书，岗位池实时标出「专业匹配」徽标和硬性不符提示，支持「只看匹配度≥60%」「隐藏硬性不符」筛选
- 🖼️ **薪资 / 学历 / 专业要求列 + 图片上传**（新增）：岗位池新增薪资、学历、专业要求列；岗位管理支持截图上传与点击放大查看
- 📝 **岗位管理**：投递记录、JD 拆解、关键词提取、经历库命中、个人判定
- 📚 **经历库**：优势 / 风险追问 / 教育背景 / 工具技能 / 能力标签 / 转型叙事 / 核实修正，另有档案概览只读速查区
- 🔍 **JD 对照**：粘贴 JD 自动按行拆解，与经历库做关键词命中（仅提示，判定权在你）
- 🆚 **JD 多岗位对比**（新增）：粘贴多条完整 JD（用分隔线隔开），自动抽取单位 / 城市 / 薪资 / 截止 / 核心要求，排成表格并排对比，可切换看原文
- 🎤 **面试准备**：面经记录 + 基于经历库预填的优势与可能被追问点

## 快速开始

> 想直接拿成品，去 [Releases](https://github.com/Diga-Wang/job-hunt-desk/releases) 下载，不用 clone 仓库
> （Release 资产名用英文，避免中文名在 GitHub 上被截断）：
> - `qiuzhao-workbench-v2.0.0.html` —— 开箱即用的独立 HTML，双击打开
> - `job-hunt-desk-full-v2.0.0.zip` —— 完整包：HTML + 素材库模板 + 填表说明 + 预览图
> - `job-hunt-desk-templates.zip` —— 只要 `jobs.json` / `experience.json` / 填表说明

1. 下载 `秋招信息工作台（共享版）.html`（本仓库根目录或 Release 里都有）
2. 双击用浏览器打开
3. 内置 14 条示例岗位 + 3 条示例经历，立即看到完整效果

无需安装、无需联网、无需后端。Windows / macOS / Linux 通用。

## 换成自己的数据

编辑 `素材库/` 中的两个文件，再在页面内导入即可。

| 文件 | 作用 |
|------|------|
| `素材库/jobs.json` | 岗位数据 |
| `素材库/experience.json` | 经历库数据 |

字段说明见 [`素材库/填表说明.md`](素材库/填表说明.md)。

**导入方式**：

- **岗位**：点击左侧「更新数据」→ 选择你改好的 `jobs.json`
- **经历库**：进入「经历库」页面 →「导入 experience.json」→ 选择文件

页面也支持直接在界面内增删改，无需再回 JSON。

「我的资质」（岗位池右上角按钮）和「JD 多岗位对比」（左侧新导航项）两个新功能不需要额外文件，直接在页面里填/粘贴即可，详见 [`素材库/填表说明.md`](素材库/填表说明.md) 第 4、5 节。

## 岗位池

![岗位池](docs/preview-pool.png)

## 目录结构

```
.
├── README.md                              本文件
├── SKILL.md                               WorkBuddy Skill 描述
├── 秋招信息工作台（共享版）.html             主程序（单文件，零依赖）
├── docs/
│   ├── preview-dashboard.png              看板预览
│   └── preview-pool.png                   岗位池预览
└── 素材库/
    ├── jobs.json                          岗位数据模板
    ├── experience.json                    经历库数据模板
    └── 填表说明.md                        字段说明与导入方式
```

## 数据隐私

- 所有数据仅存储在浏览器本地（localStorage 或你选择的文件），**不上传任何服务器**
- 本仓库仅做数据的**组织与呈现**，不提供任何数据采集功能
- 素材请使用你有权使用的渠道获取：本地文件、表格导出、手工录入、对方开放的导出 / 接口
- 不做登录态绕过、不做签名复刻、不做频率规避

## 技术说明

- 纯前端单文件 HTML，零依赖、零外链、零后端
- 数据内嵌于 HTML（`file://` 双击即见，无需 `fetch`）
- 状态、备注、删除等编辑操作通过 `localStorage` 持久化
- 移动端响应式（窄屏表格自动转卡片）

## 更新记录

见 [CHANGELOG.md](CHANGELOG.md)。

## 许可

仅供个人求职使用，可自由修改与再分发。
