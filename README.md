# 依眸音乐 · EMOusic

<p align="center">
  <a href="https://huahua-technophile.github.io/EMOsic--FeelEmo/">
    <img src="docs/showcase/readme-banner.jpg" width="1200" alt="依眸音乐，深紫夜色中唱针俯在黑胶唱片上。">
  </a>
</p>

这是我用 14 个晚上做的 Vue 2 音乐播放器，主要面向手机浏览器。深紫与乳白两套主题来自同一个念头：给深夜的听歌留一点地方。

[介绍](https://huahua-technophile.github.io/EMOsic--FeelEmo/) · [界面](#界面预览) · [运行](#在本机运行) · [源码](#源码导航)

## 界面预览

<p align="center">
  <a href="docs/showcase/theme-preview.jpg">
    <img src="docs/showcase/theme-preview.jpg" width="1040" alt="2023 年搜索页原始截图对照。左侧深紫，右侧浅色，均显示搜索建议、历史记录和列表。">
  </a>
</p>

这是同一套搜索界面的深色与浅色截图。保留了当时的页面内容，颜色是比较的重点。

[深色原图](docs/media/emosic-search-dark.png) · [浅色原图](docs/media/emosic-search-light.png) · [截图出处](https://github.com/HuaHua-Technophile/EMOsic--FeelEmo/blob/690cd448592af3967557a7f0b24861636e8e8528/README.md#-项目预览)

> 首图是生成的唱片插画。主题对照取自两张原始界面截图。

## 找到一首歌以后

- **继续逛也能换歌。** 选曲后底部出现迷你播放器。在浏览其他页面时，可以从那里横滑切歌，或者打开播放列表。
- **想细听就展开唱片。** 完整播放页把唱片和唱针放在一起，横向切换和小播放器是同一套播放体验。
- **点歌词回到那一句。** 歌词左对齐并随进度滚动。点一句，就跳到对应时间。

搜索页可以按歌曲、专辑、歌手、歌单和用户筛选，发现页则从歌单入手。我借鉴过酷狗音乐概念版、QQ 音乐、波点音乐和网易云音乐的界面，再把能用在这套播放器上的操作做进来。

## 顺着一首歌读代码

| 你在界面上做的事 | 接下来可以看哪段代码 |
| --- | --- |
| 在发现页或搜索页选中一首歌，再返回浏览 | [应用框架](src/App.vue)根据选曲状态显示底部播放器。还没选曲时，这条播放器不会出现。 |
| 想从小播放器打开完整的唱片界面 | [黑胶播放页](src/components/bigPlayer.vue)把唱片、唱针和滑动切歌放在同一处。 |
| 某句歌词没听清，点回那一句 | [歌词组件](src/components/son/lyricRendering.vue)把对应的时间交给播放器，并根据进度更新当前行。 |

想看配色时，先用上面的两张搜索页对照。想看这些交互，可从同一首歌依次经过迷你播放器、完整播放页和歌词。截图是旧版记录，实际搜索、登录、播放仍需要本机前端与 API 一起运行。

## 在本机运行

需要 Git、Node.js（含 npm）和 pnpm。网页与 API 分开启动。

### 1. 获取前端与固定版本的 API

~~~sh
git clone https://github.com/HuaHua-Technophile/EMOsic--FeelEmo.git
cd EMOsic--FeelEmo
git -c "url.https://github.com/.insteadOf=git@github.com:" submodule update --init --recursive
pnpm install
~~~

[API 子模块](https://github.com/Binaryify/NeteaseCloudMusicApi) 的旧锁文件引用了部分已失效的镜像。下面的命令仅为本次安装使用 npm 官方源，并按该子模块的依赖声明解析。

### 2. 启动 API 与前端

另开一个终端，在仓库根目录执行：

~~~sh
cd api
npm install --omit=dev --ignore-scripts --package-lock=false --registry=https://registry.npmjs.org/
npm start
~~~

回到项目根目录，把 [src/api/http.js](src/api/http.js) 的 baseURL 改到你启动的 API。前端和 API 在同一台电脑时，可用实际的本机地址，例如 http://localhost:3000。再启动前端：

~~~sh
pnpm serve
~~~

使用终端显示的前端地址预览。电脑上可以打开开发者工具切换手机视口。

### 页面能打开，搜索没有结果

先在同一台电脑上调通。分别核对两个终端的端口，在浏览器「网络」面板看搜索请求去了哪里。如果电脑可用而手机不可用，确认手机和电脑在同一局域网，并把手机访问的前端地址及 API 的 baseURL 指向电脑的局域网地址，各自保留端口。

GitHub Pages 放的是项目介绍和截图。应用的搜索、登录和实际播放依赖 API 与上游服务。API 原仓库已归档，运行时的接口和曲目可用性取决于上游。

## 源码导航

| 从哪里入手 | 能看到什么 |
| --- | --- |
| [src/App.vue](src/App.vue) | 应用框架、迷你播放器、播放列表入口 |
| [src/components/bigPlayer.vue](src/components/bigPlayer.vue) | 黑胶播放页、唱片与切歌交互 |
| [src/components/son/lyricRendering.vue](src/components/son/lyricRendering.vue) | 逐句歌词显示和点击定位 |
| [src/views/](src/views/) | 发现、搜索、歌单、专辑、歌手页面 |
| [src/api/](src/api/) | 前端 API 地址与请求封装 |

