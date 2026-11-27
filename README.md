# Pengxiang Lu | 卢鹏翔

个人学术主页。采用多页面静态目录：根目录首页、about 介绍页、project 项目详情页及附件目录。内容、样式和资源属于本个人主页。

## 目录

```text
pengxiang-homepage/
├── index.html                 # 首页
├── about/
│   └── index.html             # 完整个人介绍
├── project/
│   ├── vigiclaw/
│   │   ├── index.html         # VigiClaw 项目详情
│   │   └── attachments/       # 论文、图片、视频等项目附件
│   ├── double-foc/
│   │   ├── index.html
│   │   └── attachments/
│   └── smart-car/
│       ├── index.html
│       └── attachments/
├── assets/
│   ├── avatar.jpg             # 个人照片
│   ├── cv.pdf                 # 简历
│   ├── favicon.svg
│   ├── style.css              # 共享样式
│   ├── content.js             # 项目内容和媒体路径
│   └── script.js              # 主题、排序和项目内容加载
├── .nojekyll
└── README.md
```

## 添加论文、视频和封面

以 VigiClaw 为例，将文件放到 `project/vigiclaw/attachments/`，再编辑 `assets/content.js`：

```js
// 首页论文链接
paper: { url: "project/vigiclaw/attachments/paper.pdf", code: "https://github.com/你的用户名/仓库" }
// 对应项目的媒体字段
paper: "project/vigiclaw/attachments/paper.pdf",
video: "project/vigiclaw/attachments/demo.mp4",
image: "project/vigiclaw/attachments/cover.jpg",
code: "https://github.com/你的用户名/仓库"
```

所有媒体路径都相对于网站根目录，在首页和项目子页面通用。空路径显示待补充；mp4/webm/ogg 使用播放器，外部视频页面链接显示按钮。共享资源放 assets/，项目专属资源放对应 attachments/。

个人信息和首页时间线编辑 index.html；完整介绍编辑 about/index.html；项目文案编辑 assets/content.js，项目页的静态标题、概述等编辑对应 project/项目名/index.html。

## 本地查看

在本目录运行 `python3 -m http.server 8000`，打开 http://localhost:8000/ 。本地服务器支持 `about/` 与 `project/项目名/` 形式的目录网址。

## GitHub Pages

上传本目录内容至仓库根目录。Settings → Pages → Deploy from a branch → main → / (root) → Save。

目前仓库为 pengxiang-lu/pengxiang-lu，启用后网站地址为 https://pengxiang-lu.github.io/pengxiang-lu/ 。相对链接同时兼容该子路径和独立用户主页根路径。

## 中英文切换

所有页面右上角均有 EN / 中文 按钮，选择保存在浏览器中，跨页面生效。双语文案集中在 `assets/i18n.js`，新增中文内容后在 EN_TEXT 中加入对应翻译。简历 PDF 保持原文件，英文界面明确标为 Chinese PDF。

视觉主题采用深墨色与冰蓝 / 青色点缀，包含网格背景、蓝紫光晕、动态刻度环和研究方向条，可切换深浅模式。正文为 18–20px，项目使用宽幅图文布局。共享视觉样式位于 assets/style.css 末尾的 Research studio 区块；手机端使用双行导航和单列内容布局。

项目列表中的 Memory for VLA 已替换为 CH32V203 DOUBLE-FOC。内容来源：https://github.com/pengxiang-lu/ch32v203-double-foc 。旧 vla-memory 地址保留跳转。

## About 页

学业数据（GPA、专业排名、CET-6）与技能标签集中在 about/index.html。教育经历使用学校官网校徽：
- 华南理工大学：https://www.scut.edu.cn/new/9017/list.htm
- 南京大学：https://dawww.nju.edu.cn/info/3061/69011.htm
