# 雷霆战机 · Thunder Fighter

> **时间** 2026.06.24（大一暑假前夜）· **当时水平** 刚摸完 Canvas，一个 HTML 文件写到 2922 行 · **现在回看** 没有模块化、没有对象池（子弹每帧 new）、碰撞检测是最粗糙的矩形重叠；但那是第一次做出"能玩"的东西


> 一个单文件 HTML5 弹幕射击游戏：手机、电脑都能玩，双击即开，零依赖、零构建、零图片资源。

[![Single File](https://img.shields.io/badge/single--file-2922%20lines-6b7383)](#)
[![Canvas](https://img.shields.io/badge/Render-Canvas%202D-E34F26)](#)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

**在线试玩**：开启 GitHub Pages 后访问 `https://wangjunyu-dev.github.io/thunder-fighter/`

## 玩法

- **手机**：手指按住屏幕任意位置拖动，飞船跟着手指走
- **电脑**：鼠标按住拖动，同样跟随
- 射击是**自动**的，玩家只管走位躲弹
- 竖向 9:16 战场，随窗口自适应

## 做了什么

| 模块 | 说明 |
|---|---|
| 弹幕系统 | 直线弹、追踪弹、散射弹、环形弹、扇形弹五种生成器，敌方按波次组合投放 |
| BOSS 战 | 血条 + 多阶段弹幕，击破进入下一阶段 |
| 道具 | 消耗类道具（护盾 / 火力等），带商城面板与永久属性成长 |
| 成就 | 得分、累计击杀、单局闪避、消耗道具等维度触发，弹出式通知 |
| 存档 | `localStorage` 存进度 + **存档密钥**（导出/导入字符串，换设备可迁移） |
| 表现层 | 星空视差滚动、粒子爆炸、光晕、弹道光束、屏幕震动、浮动伤害文字 |
| 上手引导 | 内置试玩模式与操作提示，第一次进不用看说明书 |

## 技术选择

- **纯 Canvas 2D + `requestAnimationFrame`**：游戏循环自己写，`update` / `draw` 分离，帧率跟随屏幕刷新
- **全矢量绘制**：没有一个图片文件，飞船、子弹、爆炸全靠路径与渐变画出来，整包只有 120 KB
- **单文件 2922 行**：没有打包器，改完刷新就生效；代价是文件偏大，下一步该按「引擎 / 实体 / UI」拆模块
- **一套代码两种输入**：`mousedown/mousemove/mouseup` 与 `touchstart/touchmove/touchend` 映射到同一个"目标位置"，逻辑层不区分设备
- **存档做成字符串密钥**：把存档序列化后编码，既能备份也能在另一台设备恢复

## 跑起来

```bash
# 方式一：直接双击 index.html
# 方式二：起个静态服务（手机上同局域网访问）
python -m http.server 8000
```

想把 demo 发出去：仓库 Settings → Pages → Source 选 `main` 分支 `/ (root)`，一分钟就能得到一个可玩的链接。

## 目录

```
thunder-fighter/
├─ index.html    游戏本体（HTML + CSS + JS 全在一起）
├─ LICENSE
└─ README.md
```

## 已知限制

- 没有音效（浏览器自动播放策略麻烦，暂时留白）
- 难度曲线靠手调，后期波次偏硬
- 单文件结构，后续要加内容必须先拆模块

## License

MIT，见 [LICENSE](LICENSE)。
