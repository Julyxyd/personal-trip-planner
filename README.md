# Personal Trip Planner · 我的松弛旅行规划

一个面向高品质、松弛旅行的 Agent 技能。适合两人或个人旅行规划，默认优先较新且位置方便的酒店、海边停留、拍照、适量中餐、Citywalk 与景观自驾，并可生成逐日行程、酒店对比、预订清单、交互地图和 PDF。

## 能做什么

- 多数日期默认 10:30–11:00 出发，避免每天早起和赶路。
- 酒店优先较新、位置好、品质高；每个基地提供多个有差异的选择。
- 海边安排连续停留，而不是快速打卡；购物与次要景点在冲突时主动删减。
- 长途旅行穿插 2–3 顿中餐，并提示活海鲜时价、重量和份量。
- 景观路段优先自驾，正式品酒日不自驾；尽量减少重复取还车和无效折返。
- 特色民宿只在顺路且能提升体验时安排 1–2 晚，同时提供酒店替代项。
- 输出“需要尽快预订”的分级清单，而不是把所有事项都写成立即预订。

## 安装

将整个 `personal-trip-planner` 目录放入支持 `SKILL.md` 的 Agent 技能目录。

在程小帮桌面端，可将目录放到全局技能目录，或打开「设置 → 扩展 → 技能」按页面提供的安装入口操作。安装后确认技能处于启用状态。

## 使用

直接用自然语言提出旅行需求，例如：

```text
帮我规划两人日本9天行程，下午抵达，想看海、住好酒店，安排一天自驾。
```

```text
做一份意大利8天松弛行程，要有酒庄和中餐，不要每天早起。
```

在支持斜杠技能的环境中，也可以输入 `/personal-trip-planner`。

## 文件结构

```text
personal-trip-planner/
├── SKILL.md
├── assets/
│   └── template.html
└── references/
    ├── preferences.md
    ├── planning.md
    └── research-and-output.md
```

## 使用边界

- 本技能只做规划和信息整理，不会自动支付或完成真实预订。
- 营业时间、票价、房态、航班和库存以实际官方页面为准。
- 公开分享行程前，请移除证件、订单号、住址和联系方式等敏感信息。

## 来源与许可

地图模板修改自 [zrainbowk/trip-map-builder](https://github.com/zrainbowk/trip-map-builder)，该项目基于 [hiyeshu/trip-map-builder](https://github.com/hiyeshu/trip-map-builder) 修改增强；上游项目 README 声明采用 MIT 许可。详见 `NOTICE.md` 与 `LICENSE`。
