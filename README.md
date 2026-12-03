# 依眸音乐 · EMOusic

<p>
  <img src="docs/media/emosic-cover.png" alt="依眸音乐封面，深紫色背景与一张粉紫色唱片" width="960">
</p>

**静心感受深夜里的忧伤。**

依眸音乐是我用 14 个晚上做的 Vue 2 音乐播放器。界面围绕手机上的几个动作展开：找一首歌，从底部横滑切歌，再打开唱片看歌词。深紫和乳白是我选的两套颜色，灵感来自酷狗音乐概念版、QQ 音乐、波点音乐和网易云音乐的界面。

[看在线项目介绍](https://huahua-technophile.github.io/EMOsic--FeelEmo/)

## 为什么做成这样

播放器分成了两层。选曲后，继续浏览时可以用底部的迷你播放器换歌。想细听时再展开黑胶播放页，点一句歌词，就能回到对应的时间。

界面用了深紫和乳白两套颜色，以及半透明背景、展开和返回时的过渡。下面的两张图用同一个搜索页对照配色，能看到颜色不同、页面布局相同。

## 界面里有什么

- **横滑切歌。** 底部迷你播放器可滑到上一首或下一首。点开后是黑胶唱片式播放页。
- **点歌词跳转。** 左对齐的歌词随播放进度滚动，点一句可跳到那句的时间。
- **发现、搜索和播放列表。** 从发现页找歌单，也可以搜索歌曲、专辑、歌手、歌单和用户。界面有深色和浅色两套主题。

## 界面预览

<p>
  <img src="docs/media/emosic-search-dark.png" alt="深色主题的搜索建议、搜索历史与热搜榜" width="235">
  <img src="docs/media/emosic-search-light.png" alt="浅色主题的搜索建议、搜索历史与热搜榜" width="235">
</p>

两张 2023 年的原始截图。搜索建议、历史和热搜榜在深色与浅色界面里沿用同一套布局。

## 在本机运行

准备 Git、Node.js（含 npm）和 pnpm。在支持 Vue CLI 5 的 Node.js 环境中执行：

```sh
git clone https://github.com/HuaHua-Technophile/EMOsic--FeelEmo.git
cd EMOsic--FeelEmo
git -c "url.https://github.com/.insteadOf=git@github.com:" submodule update --init --recursive
pnpm install
```

`api/` 是 [Binaryify/NeteaseCloudMusicApi](https://github.com/Binaryify/NeteaseCloudMusicApi) 的子模块。上面的 Git 命令用 HTTPS 拉取仓库锁定的版本，无需配置 GitHub SSH 密钥。另开一个终端启动 API：

```sh
cd api
npm install --omit=dev --ignore-scripts --package-lock=false --registry=https://registry.npmjs.org/
npm start
```

API 的旧锁文件引用了部分已失效的镜像地址。上面的安装命令临时使用 npm 官方源，并按 API 的 `package.json` 解析依赖。

回到项目根目录，把 [`src/api/http.js`](src/api/http.js) 里的 `baseURL` 改成你实际的 API 地址。同一台电脑打开页面时可用 `http://localhost:3000`。接着运行：

```sh
pnpm serve
```

电脑上打开终端给出的前端端口，通常是 `http://localhost:8080`，同时让 API 使用 `localhost`。桌面浏览器可切换到手机视口查看界面。如果用同一局域网内的手机访问，把前端地址和 `baseURL` 的主机名都换成运行服务的电脑的局域网地址，端口各自保留。

GitHub Pages 展示项目和截图。搜索、登录和实际播放依赖 API 及其上游服务。API 仓库已归档，具体接口和曲目能否使用取决于上游当前状态。

### 页面打开了，搜索没结果

先在运行服务的电脑上调通前端与 API。分别核对两个终端给出的端口，再在浏览器开发者工具的「网络」面板检查搜索请求发到了哪里。如果电脑能用、手机不能用，确认手机和电脑在同一局域网，并使用电脑的局域网地址而不是 localhost。

## 源码导航

第一次读代码，可以先看应用框架，再看黑胶播放页和歌词组件。要调试网络请求，从 [src/api/](src/api/) 进入。前端和 API 子模块之间通过这里的请求封装连接。

| 路径 | 内容 |
| --- | --- |
| [`src/App.vue`](src/App.vue) | 应用框架、迷你播放器与播放列表入口 |
| [`src/components/bigPlayer.vue`](src/components/bigPlayer.vue) | 黑胶播放页 |
| [`src/components/son/lyricRendering.vue`](src/components/son/lyricRendering.vue) | 歌词显示及定位 |
| [`src/views/`](src/views/) | 发现、搜索、歌单、专辑和歌手等页面 |
| [`src/api/`](src/api/) | API 地址与请求封装 |

