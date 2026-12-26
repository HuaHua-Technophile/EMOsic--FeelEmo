<p align="center">
  <a href="https://huahua-technophile.github.io/EMOsic--FeelEmo/">
    <img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/EMOsic--FeelEmo@main/docs/showcase/readme-banner.jpg" width="1200" alt="项目插画，深紫色的唱片与唱针。">
  </a>
</p>

<h1 align="center"><a name="依眸音乐--emousic"></a><a name="-依眸音乐--emousic"></a>🎧 依眸音乐 · EMOusic</h1>

<div align="center">
  <a href="#guide-4"><img alt="Vue 2" src="https://img.shields.io/badge/Vue%202-6252ac?style=flat-square"></a>
  <a href="#guide-1"><img alt="移动端" src="https://img.shields.io/badge/%E7%A7%BB%E5%8A%A8%E7%AB%AF-087c90?style=flat-square"></a>
  <a href="#guide-2"><img alt="歌词同步" src="https://img.shields.io/badge/%E6%AD%8C%E8%AF%8D%E5%90%8C%E6%AD%A5-7250bd?style=flat-square"></a>
</div>

<div align="center">

**依眸音乐是一款主要给手机浏览器用的 Vue 2 播放器。** 选一首歌，底部的小播放器会跟着你在发现页和搜索页之间走。想细听时就把唱片展开，也可以点歌词，回到想重听的那一句。

</div>

<p align="center">
  <a href="#界面预览"><strong>看两套主题</strong></a> · <a href="#找到一首歌以后">跟一首歌</a><br>
  <a href="#在本机运行">本机运行</a> · <a href="https://huahua-technophile.github.io/EMOsic--FeelEmo/">项目介绍</a>
</p>

<div align="center">

*🌙 静心感受深夜里的忧伤。这个播放器是我用 14 个夜晚做出来的。*

</div>

<a name="界面预览"></a>

<a name="guide-1"></a>

## 🌓 界面预览

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/EMOsic--FeelEmo@main/docs/showcase/theme-preview.jpg">
    <img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/EMOsic--FeelEmo@main/docs/showcase/theme-preview.jpg" width="1040" alt="2023 年的两张搜索页截图。左为深紫，右为乳白，同一布局包含搜索建议、历史记录和热搜。">
  </a>
</p>

<div align="center">

**同一个搜索页，两种夜色。** 左右对照用的是 2023 年原始界面截图，可以直接看出搜索框、历史与热搜榜在两套配色里的区别。封面上的唱片是后来为项目介绍制作的插画。

</div>

<div align="center">

[深色原图](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/EMOsic--FeelEmo@main/docs/media/emosic-search-dark.png) · [浅色原图](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/EMOsic--FeelEmo@main/docs/media/emosic-search-light.png) · [最初的界面档案](https://github.com/HuaHua-Technophile/EMOsic--FeelEmo/blob/690cd448592af3967557a7f0b24861636e8e8528/README.md#-项目预览)

</div>

我当时从酷狗音乐概念版、QQ 音乐、波点音乐和网易云音乐里找过参考。深紫和乳白是这套界面的底色，页面之间切换时，半透明面板还会露出下层内容。大播放器保留了唱片和唱针，歌词则做成左对齐，顺着每行读就行。

<a name="找到一首歌以后"></a>

<a name="guide-2"></a>

## 💿 找到一首歌以后

<div align="center">

[![播放流程示意。先从搜索或歌单选中曲目，再打开底部迷你播放器，最后点击歌词跳到对应时间。](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/EMOsic--FeelEmo@main/docs/showcase/listen-sequence.jpg)](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/EMOsic--FeelEmo@main/docs/showcase/listen-sequence.jpg)

</div>

可以从发现页的歌单开始，或者到搜索页按歌曲、专辑、歌手、歌单和用户找。要走一遍播放器的交互，在本机选一首能播放、带同步歌词的曲目，按下面三步看。

1. **选中曲目，再回到列表。** 底部应出现迷你播放器。若播放列表里已经有相邻曲目，横滑就能切换。
2. **打开完整播放页。** 点底部的小播放器，进入带唱片和唱针的播放页。这里也可以横滑切歌。
3. **点到没听清的那句。** 在歌词页点一句，看播放位置是否跳到对应时间。当前歌词行会随播放进度更新。

> [!NOTE]
> 项目介绍页可以直接看截图和交互说明。要搜索或播放，先启动本机前端和仓库锁定的 API 服务。这个 API 的上游项目已归档，接口和具体曲目的可用性取决于上游。

<a name="顺着一首歌读代码"></a>

## 🧭 顺着一首歌读代码

1. **选曲后才出现小播放器**  
   [应用框架](src/App.vue)根据选曲状态显示底部播放器。
2. **唱片、唱针和滑动切歌**  
   [完整播放页](src/components/bigPlayer.vue)把三个交互放在一起。
3. **点歌词跳到对应时间**  
   [歌词组件](src/components/son/lyricRendering.vue)把这一行的时间交给播放器。

<a name="在本机运行"></a>

<a name="guide-4"></a>

## 🛠️ 在本机运行

需要 Git、Node.js（含 npm）和 pnpm。开两个终端，一个跑 API，一个跑前端。

### 1. 获取前端与固定版本的 API

~~~sh
git clone https://github.com/HuaHua-Technophile/EMOsic--FeelEmo.git
cd EMOsic--FeelEmo
git -c "url.https://github.com/.insteadOf=git@github.com:" submodule update --init --recursive
pnpm install
~~~

### 2. 启动 API 与前端

[API 子模块](https://github.com/Binaryify/NeteaseCloudMusicApi)的旧锁文件引用了部分已失效的镜像。以下安装方式从 npm 官方源按子模块的依赖声明解析，不会修改原来的锁文件。

~~~sh
cd api
npm install --omit=dev --ignore-scripts --package-lock=false --registry=https://registry.npmjs.org/
npm start
~~~

**第二个终端：启动前端**

回到项目根目录。把 [src/api/http.js](src/api/http.js) 的 `baseURL` 填成实际启动的 API 地址。同一台电脑上可以用 `http://localhost:3000`，端口以 API 终端为准。

~~~sh
pnpm serve
~~~

打开前端终端显示的地址。在桌面浏览器里，可以先切到手机视口，再从搜索开始走一遍上面的操作。

### 页面能打开，搜索没有结果

<details>
  <summary>🔎 展开排查步骤</summary>

先在运行服务的那台电脑上打开页面。在浏览器「网络」面板找到搜索请求，确认它指向 API 端口。前端能加载只说明页面服务已启动。若请求已经到了 API，再查 API 终端的错误。

电脑上可用、手机上不可用时，确认两台设备在同一局域网。手机访问的前端地址和前端配置里的 API 地址都应使用电脑的局域网地址，并分别保留各自的端口。

</details>

<a name="源码导航"></a>

## 📂 源码导航

| 入口 | 内容 |
| --- | --- |
| [src/App.vue](src/App.vue) | 根组件、迷你播放器和播放列表入口 |
| [src/views/](src/views/) | 发现、搜索、歌单、专辑和歌手页面 |
| [src/store/](src/store/) | 播放与界面使用的 Vuex 状态 |
| [src/router/](src/router/) | 页面路由 |
| [src/api/](src/api/) | API 地址、请求与接口封装 |
| [package.json](package.json) | Vue 2、Vant、Swiper 等依赖和可用命令 |

遇到问题时，欢迎在 [Issues](https://github.com/HuaHua-Technophile/EMOsic--FeelEmo/issues) 说明使用的浏览器、前端和 API 版本，以及卡在搜索、选曲还是歌词哪一步。
