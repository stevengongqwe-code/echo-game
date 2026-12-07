# ECHO · 回响

一款零后端依赖、单文件运行的交互式探索网页游戏，基于 **原生 WebGL + Canvas 2D HUD + 程序化 Web Audio 合成音频** 构建。

- **在线试玩（GitHub Pages）**：https://stevengongqwe-code.github.io/echo-game/

## 游戏特性与技术实现

- **四幕探索世界**：涵盖 `AMBER`、`VERDANT`、`VIOLET`、`PALE` 四个氛围区域，支持本地存档续玩、检查点回溯与指引开关。
- **双端交互支持**：
  - 桌面端：`WASD` / 方向键移动，`Space` 触发共鸣与交互；
  - 移动端：自适应左下角虚拟摇杆（`#joy-zone`）与交互按钮（`#btn-mobile-act`）。
- **程序化音频引擎**：内置基于浏览器 `AudioContext` 的合成环境音与共鸣音效（默认静音，可在菜单或顶栏随时开关，偏好保存在 `localStorage`）。
- **单文件架构**：全部样式、WebGL 渲染器、输入控制、关卡与音频逻辑集成在 `index.html` 中，可直接在任意静态 HTTP 服务下运行。

## 文件结构

```text
├── .nojekyll               # 禁用 GitHub Pages Jekyll 处理
├── index.html              # 完整游戏单文件（WebGL + HUD + 程序化音频）
└── .github/workflows/ci.yml # HTML 完整性与内联 JS 语法检查
```

## 本地预览与校验

```bash
python3 -m http.server 8000 --bind 127.0.0.1
# 打开 http://127.0.0.1:8000/
```

## 版权声明

《ECHO · 回响》为原创互动游戏项目，WebGL 场景、程序化音频设计与代码保留所有权利（All Rights Reserved），未经授权不开放开源许可。
