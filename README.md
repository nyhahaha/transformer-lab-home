# Transformer Lab · 从好奇到理解

一个面向不同学习背景的 Transformer 学习导航首页，把专业探索与零基础科普汇集到同一个入口。

**[打开在线首页](https://nyhahaha.github.io/transformer-lab-home/)**

## 选择你的学习路径

| 入口 | 适合人群 | 学习方向 | 网站 |
| --- | --- | --- | --- |
| 左侧 · 专业版 | 有基础的学习者、开发者与研究人员 | 深入模型架构、注意力机制与计算过程 | [Transformer Lab](https://liuchang0817.github.io/transformer-lab/) |
| 右侧 · 科普版 | 零基础学习者与对 AI 感兴趣的读者 | 从直观解释出发，理解 AI 如何生成文字 | [Transformer Generation Lab](https://nyhahaha.github.io/transformer-generation-lab/) |

本仓库提供统一导航首页，点击按钮后进入各自独立的网站。两个学习网站的内容由对应项目维护。

## 页面特点

- 桌面端左右双卡片：绿色专业版入口与暖橙色科普版入口。
- 手机端自动切换为上下排列。
- 原生 HTML、CSS 与内联 SVG，无需安装依赖或执行构建。
- 支持键盘焦点提示，并适配系统“减少动态效果”偏好。

## 文件结构

```text
transformer-lab-home/
├── index.html   # 首页，包含样式与 SVG 插图
└── README.md    # 项目说明
```

## 本地预览

下载仓库后，直接用浏览器打开 `index.html` 即可预览首页。进入两个学习网站需要联网。

也可以在仓库目录启动本地静态服务器（需要 Python 3）：

```bash
python -m http.server 8000
```

然后访问 [http://localhost:8000](http://localhost:8000)。

## 更新与部署

网站通过 GitHub Pages 发布，当前发布来源为 `main` 分支的根目录 `/ (root)`。

1. 修改 `index.html` 中的文案、样式或按钮链接。
2. 将更改提交到 `main` 分支。
3. 在仓库 **Actions** 页面查看 `pages build and deployment` 的执行结果。
4. 部署成功后，打开在线首页查看更新。

如需迁移到其他仓库，可在 **Settings → Pages** 中选择 **Deploy from a branch**，并设置对应分支与根目录。
