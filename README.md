# Christmas Tree · v17.6

一棵会发光、会飘雪、会放烟火的圣诞树。单文件、零依赖，双击 `index.html` 即可运行。

## 特性

- **3D 粒子树**：约 2500 个针叶粒子沿螺旋锥面分布，带透视投影与缓慢自转
- **缠绕灯串**：六种颜色的光点沿螺旋线分布，独立呼吸闪烁
- **顶端星芒**：旋转星芒 + 脉动光晕
- **飘雪系统**：三层雪花视差，可切换小 / 中 / 大三档雪量
- **交互烟火**：点击或轻触画面任意处放一朵烟火；空格键同样有效
- **音效**：点击的铃音 + 可开关的《铃儿响叮当》合成旋律（WebAudio，无需音频文件）
- **自适应**：桌面 / 手机横竖屏均适配；支持 `prefers-reduced-motion`
- **零依赖**：无 CDN、无外部图片、无字体下载，离线可用

## 使用

直接双击 `index.html`，或在目录内起一个静态服务器：

```bash
python -m http.server 8080
# 浏览器访问 http://localhost:8080
```

## 部署到 GitHub Pages

1. 新建仓库（如 `christmas-tree`），把本目录文件推送到 `main` 分支
2. 仓库 `Settings → Pages`，Source 选择 `Deploy from a branch`，分支 `main` / 目录 `/ (root)`
3. 等待约 1 分钟，访问 `https://<用户名>.github.io/christmas-tree/`

`.nojekyll` 已包含，用于跳过 Jekyll 处理，保证静态文件原样发布。

## 目录

```
Christmas-tree-v17.6/
├── index.html    # 全部代码（HTML + CSS + JS）
├── .nojekyll     # GitHub Pages 跳过 Jekyll
└── README.md
```

## 版本

- v17.6 — 粒子密度、灯串配色与星芒尺寸调优；新增雪量三档、铃儿响叮当与移动端适配
