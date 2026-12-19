# personal-card

叶泽楷的个人网站。简介、项目、博客和联系方式放在同一套页面里，并部署在 GitHub Pages。

**线上地址：** [https://yezekai-lab.github.io/personal-card/](https://yezekai-lab.github.io/personal-card/)

![个人网站首页：导航、自我介绍，以及可切换的灵感球体](docs/home.png)

站点使用 `HashRouter`，地址带 `#`。例如项目页是 [`/#/projects`](https://yezekai-lab.github.io/personal-card/#/projects)。

## 网站里有什么

公开文案在 [`public/content.json`](public/content.json) 和 [`public/blog.json`](public/blog.json)。浏览器里如果留有未发布草稿，页面优先显示草稿（localStorage）；没有草稿时再读取这两份 JSON。编辑页的「重置为默认」回到 [`src/data/content.js`](src/data/content.js)。

当前内容：

- 叶泽楷，Software Engineer，温州
- 简介：热爱编程，正在学习 Python、C 语言、交互体验和产品思维
- 技能：C/C++、Python、Git、GitHub Pages
- 关注领域：前端开发、技术分享、持续学习、产品思维

### 页面

| 路径 | 页面 | 内容 |
| --- | --- | --- |
| `/` | 首页 | 头像与简介、「探索我的项目」「聊一聊」、四个关注领域、灵感球体、通向项目 / 关于 / 博客的三张卡片、技能与日常标签、一句座右铭、页脚和状态栏 |
| `/blog` | 博客 | 文章列表，按日期从新到旧。没有摘要时取正文前 90 个字。列表为空时提示去编辑页写第一篇 |
| `/blog/:id` | 文章 | 标题、日期、段落和图片。找不到对应 id 时显示「文章不存在」 |
| `/projects` | 项目 | 按内容文件渲染项目卡片，见下表 |
| `/about` | 关于 | 简介、学习路径、兴趣与日常 |
| `/contact` | 联系 | 城市「温州 / 线上」，以及邮箱、GitHub、网站 |
| `/edit` | 编辑内容 | 修改文案和博客，导入或导出 JSON，并发布到 GitHub |

导航有首页、博客、项目、关于、联系，以及浅色 / 深色切换。宽度在 720px 以下时，主导航收成菜单，Esc 可关闭。页首有「跳到主要内容」。未匹配的路径会回到首页。除编辑页外，右下角有「编辑内容」。

关于页的学习路径是四段自述：现在的前端开发与交互体验、进行中的 Python 学习、进行中的 C 语言学习，以及起步阶段的 Git 与 GitHub Pages。

### 项目页上的卡片

卡片全部来自内容文件。目前只有第一张带有仓库和演示链接。

| 标题 | 状态 | 链接 |
| --- | --- | --- |
| 个人名片网站 | 在线 | 本仓库与线上站点。标签为 React、Vite、Framer Motion |
| Python 小工具 | 进行中 | 只有标题、描述和标签 |
| C 语言练习 | 进行中 | 只有标题、描述和标签 |
| 更多作品，敬请期待 | 占位 | 灰色占位卡片 |

### 博客

[`public/blog.json`](public/blog.json) 里目前有一篇：《鉴定为吃烧烤吃的》，日期 2026-10-11。正文是一段文字，配图在 [`public/blog/pmv3z0xe7-mv3z3ue0.jpg`](public/blog/pmv3z0xe7-mv3z3ue0.jpg)。

文章下方用 [giscus](https://giscus.app) 加载评论，仓库为 `yezekai-lab/personal-card`，分类为 Announcements，语言为 `zh-CN`。网站切换浅色 / 深色时，评论区主题会跟着变。

## 交互

这些行为都在当前页面里：

- **主题。** 在浅色和深色之间切换，记在 localStorage 的 `theme`。第一次打开时跟随系统 `prefers-color-scheme`。
- **灵感球体。** 点击球体或「构建 / 想象 / 玩心」，在三种文案间切换，也可以暂停动效。鼠标悬停时球体轻微倾斜。系统开启「减少动态效果」后，球体保持静态。
- **指针倾斜。** 首页三张入口卡片和项目卡片随鼠标轻微倾斜。倾斜只响应鼠标指针。
- **磁吸按钮。** 首页「探索我的项目」在鼠标靠近时轻微跟随指针。
- **头像。** 点击后弹出一条随机座右铭，并播放旋转和彩纸。减少动态效果时只弹出文字。
- **座右铭。** 首页底部随机显示一条，按钮可换下一句。现有六句，作者是 Linus Torvalds、Donald Knuth、Edsger W. Dijkstra、Harold Abelson、Brian Kernighan、Dennis Ritchie。
- **状态栏。** 每 4 秒切换一条状态，例如「正在敲代码」「学习 C/C++ 中」。旁边显示「温州」和浏览器本地时间。
- **Konami Code。** 键盘依次输入 ↑ ↑ ↓ ↓ ← → ← → B A，会提示「彩蛋！Konami Code」并放出彩纸。
- **复制联系方式。** 在联系页点击邮箱、GitHub 或网站地址，复制到剪贴板，并提示「已复制」加上该项名称，例如「已复制邮箱」。
- **向下探索。** 首页该按钮滚到「不止于代码」。减少动态效果时改为直接跳转。

## 编辑和发布

`/#/edit` 里的修改先留在当前浏览器。可以导出或导入 `content.json`，清除草稿，或重置为 `src/data/content.js` 中的默认文案。博客草稿也可以单独清除。

「发布到网站」和「发布博客」使用保存在本浏览器 localStorage 里的 GitHub Token（键名 `personal-card-gh-token`），调用 GitHub Contents API，把文件提交到 `yezekai-lab/personal-card` 的 `main` 分支：

- 站点文案写入 `public/content.json`
- 博客写入 `public/blog.json`
- 新图片先压成 JPEG（长边不超过 1600 像素），再提交到 `public/blog/`

提交进入 `main` 后，由下面的 GitHub Actions 重新构建并发布。

## 技术栈

- React 18
- Vite 6（`@vitejs/plugin-react`）
- React Router 6，入口使用 `HashRouter`（见 `src/main.jsx`）
- Framer Motion 11
- 手写 CSS：`src/index.css`、`src/design.css`、`src/motion.css`。浅色 / 深色用 CSS 变量，导航栏使用 `backdrop-filter`
- GitHub Actions 部署到 GitHub Pages
- 文章评论使用 giscus

## 本地运行

需要 Node.js 和 npm。部署工作流使用 Node.js 20。

```bash
npm install
npm run dev
```

开发服务器默认在 [http://localhost:5173/](http://localhost:5173/)。本地 `vite.config.js` 的 `base` 是 `/`，页面地址形如 `http://localhost:5173/#/blog`。

```bash
npm run build
```

`npm run build` 会带上 `--base=/personal-card/`，产物在 `dist/`，与 GitHub Pages 的子路径一致。

## 部署

[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) 在推送到 `main` 或手动触发时运行：使用 Node.js 20 执行 `npm ci` 和 `npm run build`，再把 `dist` 发布到 GitHub Pages。

线上站点：[https://yezekai-lab.github.io/personal-card/](https://yezekai-lab.github.io/personal-card/)

## 目录

```text
src/pages/                 首页、博客、文章、项目、关于、联系、编辑
src/components/            导航、灵感球体、卡片倾斜、评论、复制等
src/context/               内容、提示、彩纸
src/data/content.js        默认文案
public/content.json        已发布的站点内容
public/blog.json           已发布的博客
public/blog/               博客图片
.github/workflows/deploy.yml
```
