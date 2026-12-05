# 易用TV助手

<p align="center">
  <img src="docs/images/brand-icon.png" width="160" alt="易用TV助手">
</p>

> MBTI 说我是个紫人，那我手搓 AI 做的东西应该还靠谱，规矩也还立得住，这个小玩意儿你们应该用起来不烧心~~如果烧心了，跟我说~~

> ⚠️ **本项目与本页收录的所有软件，均仅供学习研究，不做商用。**

## 为什么做

我们这一代人，很多东西都是自己摸索学会的。可现在的电视和盒子越做越花，看个电视先过会员验证，再挨一轮广告，遥控器上几十个按钮，老人根本找不到北。

家里老人常卡在这几件事上：字太小、按钮藏得深；手机里的照片想放到电视上看，得先学一遍投屏；传个文件只能插 U 盘；给电视装个应用，电视连浏览器都没有，还得把网址抄到手机上再传过去。这些事在别的软件里都是分开做的，有的还得先注册账号。

我就想把这些事摆在一页上，字放大，遥控器按一按就能用。不注册、不弹广告、不偷偷上传，不联网的功能照样能用。说到底就是让不擅长折腾电子产品的人，自己也能把电视用明白——这是我做它唯一的目的。

顺带也想证明一件事：普通人用 AI，也能手搓出自己真正想要的东西。

## 干什么

主功能：扫码遥控、投屏、传文件、开源应用商店、订阅推送。

**开源应用商店**：收录经过验证的电视应用，支持分类浏览与安装；下载镜像优先，国内快。

正式版 1.0 最低要安卓 5.0（API 21），兼容电视、盒子与手机，自动识别设备与 32/64 位架构。

极简桌面基于 [Clean Your TV](https://github.com/Gathin23/cleanyourtv) 二次开发，详见[致谢](#致谢)。

## 简化版

正式版要求安卓 5.0 及以上。
简化版要求安卓 2.3 到 4.4（占用性能极低）。

简化版是正式版的低端互补版，同为 1.0 正式发行。能装正式版就装正式版。

## 下载

短链 <https://clck.ru/3WbUJx>　GitHub <https://github.com/pangtugg/easytv-partner>

使用帮助：[docs/使用帮助.md](docs/使用帮助.md)（各模块干嘛用、怎么点进去用）

## 更新记录

- **v1.5.4**（2026-12-05）：短剧分类新增 MyDouyin TV，红果系列同步最新版本；64 位电视优先下载 64 位版，商店下载线路改用最新实测清单。

## 截图

| | |
|---|---|
| ![主界面](docs/images/01_home.png) | ![开源应用商店](docs/images/14_store.png) |
| 主界面 | 开源应用商店 |
| ![垃圾清理](docs/images/10_clean.png) | ![设置](docs/images/11_settings.png) |
| 垃圾清理 | 设置 |
| ![性能测试](docs/images/13_perf.png) | ![关于](docs/images/12_about.png) |
| 性能测试 | 关于 |

## 推荐应用

商店现已收录 **147 款**电视应用，均为开源或社区维护作品，大致分影视、直播、音乐、工具四大类，按各自项目说明使用。

优先推荐 MYTV家族系列 5 款——myDV、myMusic、myHotpot、mytv直播壳、myBV，作者 [mytv-android](https://github.com/mytv-android)。其余推荐：短剧之家（[jackherex](https://github.com/jackherex/duanjuzhijia-down-tv)）、Aerial（[pengchujin](https://github.com/pengchujin/aerial-tv)）。

除上面点名的这几款，其余应用都已收纳在易用TV助手的开源应用商店里。装好应用后进「开源应用商店」，按分类挑、点一下就下载安装，不用另外去找安装包。

## 致谢

**极简桌面基于 [Clean Your TV](https://github.com/Gathin23/cleanyourtv) 二次开发**，原作者 [@Gathin23](https://github.com/Gathin23)，感谢开源分享。

其余模块只借鉴思路：tv-detox 的桌面做减法、Clash Meta 的订阅导入、红果与抖音TV 社区的遥控交互、BT 的电视端播放。

## 反馈与授权

抖音 8700251，或 [Issues](https://github.com/pangtugg/easytv-partner/issues)。

[Apache 2.0](LICENSE)，另加两条：只供学习研究，禁商用；二次分发须署名「易用TV助手 / 胖兔 / 抖音 8700251」。
