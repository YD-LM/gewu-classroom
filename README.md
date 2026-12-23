<div align="center">

# 🔬 格物课堂 · 走进聚变电站与炼铝厂

**面向高中课堂的离线三维物理 / 化学交互课件与可操作实验平台**

![Three.js](https://img.shields.io/badge/3D-Three.js_/_WebGL-000000?style=flat-square&logo=threedotjs&logoColor=white)
![ECharts](https://img.shields.io/badge/Data-ECharts-AA344D?style=flat-square)
![Playwright](https://img.shields.io/badge/QA-Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Offline](https://img.shields.io/badge/Deploy-Offline_Static-0969DA?style=flat-square)
![Award](https://img.shields.io/badge/Award-2026_Qoder_StudyHack_三等奖-FFA657?style=flat-square)

</div>

> 一句话概括：把**聚变装置物理课《环心》**与**拜耳法化学课《从铝土矿到铝锭》**搬进浏览器——离线可运行、设备可剖面拆解、实验可调参对比、课堂可投影演示。本项目获 **2026 Qoder 高校创造力大赛 StudyHack（学习科研）赛道三等奖**，本人承担约 **90% 的开发工作**。

---

## 🖼️ 课程实机画面

### 从铝土矿到铝锭 · 拜耳法三维工厂化学课

![拜耳法三维工厂课程界面](assets/chemistry.png)

### 环心 · 聚变装置三维物理课

![聚变装置三维课程界面](assets/physics.png)

---

## ✨ 核心亮点与功能

| 模块 | 实现内容 | 教学与工程价值 |
| --- | --- | --- |
| **三维设备拆解与剖面** | Three.js / WebGL 构建聚变装置与炼铝核心设备 | 支持旋转观察、剖面切换与重点部件高亮 |
| **12 工段流程可视化** | 完整呈现拜耳法 **10 个主工段 + 2 个辅助工段** | 按真实物料路径串联前后工序，降低抽象理解成本 |
| **可操作化学实验台** | 支持投料、加热强度/时长调节、开阀与批次保存 | 学生可横向对比多组条件下的铝溶出率与能耗变化 |
| **数据图表与任务单** | 集成 ECharts 对比教学模型指标 + 配套教师参考 | 将“观察现象 → 调整变量 → 解释数据”闭环 |
| **状态与返回位置恢复** | 基于 URL 参数与锚点记录原工段 | 从详情课件返回主流程时不丢失浏览位置 |
| **全离线静态运行** | 无外部模型 API、无 Key 依赖、内置第三方许可 | 适配教室本地网络与无网投影环境 |

---

## 🛠️ 技术栈与选型理由

`HTML5` · `CSS3` · `JavaScript` · `Three.js` · `WebGL` · `ECharts` · `Playwright` · `URL Params / Hash`

- 选择 **离线静态架构** 而非重型前端框架，确保拷到任意教室电脑即可双击演示，零安装成本。
- 引入 **Playwright** 对桌面、投影与手机三类视口做交互与返回位置回归检查，保证课堂演示稳定性。

---

## 👤 我的核心贡献（约 90% 开发）

- 独立完成主要三维课件场景、拜耳法工厂工艺流转页面、可操作化学实验逻辑与 ECharts 数据可视化。
- 设计并实现跨页面返回定位恢复机制（URL 参数 + 锚点）。
- 使用 Playwright 自动化检查多视口布局与核心操作链路。

---

## 📁 目录结构

```text
.
├── index.html        # 格物课堂总入口
├── chemistry/        # 拜耳法炼铝三维工厂课件、实验台、ECharts 与第三方许可证
├── physics/          # 聚变装置《环心》三维物理课件
├── media/            # 缩略图与矢量图标资源
├── assets/           # README 展示截图
├── chemistry.html    # 化学课快捷跳转页
├── physics.html      # 物理课快捷跳转页
└── site.css / gallery.js / viewer.js
```

---

## 🚀 本地预览

直接打开根目录 [`index.html`](index.html)，或通过任意静态服务器启动：

```bash
python -m http.server 8080
# 访问 http://localhost:8080/
```

---

## 📝 迭代历程

| 时间 | 更新内容 |
| --- | --- |
| `2026-12-22` | 上传离线三维课件源码与第三方许可证，补充桌面/投影/手机检查说明与两张实机演示截图 |
| `2026-12-23` | 升级为面试官可读版 README，补充功能价值矩阵、技术选型理由、目录结构与迭代记录 |

## ⚠️ 已知局限与下一步

- 当前实验数据采用教学简化模型，用于定性与趋势对比。
- 后续计划补充自动化截图回归脚本与更细粒度的工段知识卡片。
