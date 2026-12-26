# 岁启新章 · 战神大人生辰吉乐

给战神大人的新岁生日互动网页。

> 上联：新年新岁新气象，驱妖驱邪驱神人。
> 下联：多福多乐多顺心，少祸少病少生气。

两扇贴着这副对联的朱门、六枚要击退的墨色符印、六只红封、一座红金蛋糕、一场烟花，还有一封只写给她的信。配乐是坂本龍一的《Merry Christmas, Mr. Lawrence》。

**在线打开：** https://cccwwwhhh222.github.io/zh-zihan-birthday/

**上一版 · 圣诞雪夜：** https://cccwwwhhh222.github.io/zh-zihan-birthday/christmas.html

[![岁启新章页面预览](assets/preview.png)](https://cccwwwhhh222.github.io/zh-zihan-birthday/)

## 可以做什么

- **叩门入岁**：点「叩门 · 入岁」，两扇朱门向两边打开，同时响起《Merry Christmas, Mr. Lawrence》，金粉、烟花和彩纸一起落下来。
- **第一章 · 镇岁**：妖、邪、神人、祸、病、气六枚墨色符印围着「镇」字金印转。点一下击退一个；六个全部退散后，金印变成「诸邪退散」，烟花升空。
- **第二章 · 接福**：六只红封，拆开是「福、乐、顺、安、康、财」六份新岁彩头。
- **第三章 · 许愿**：红金三层蛋糕上有五支蜡烛。点「许愿 · 吹蜡烛」；如果浏览器允许，也可以点「用麦克风吹蜡烛」，真的吹一口气把火苗吹灭。蜡烛灭后弹出愿望卡。
- **第四章 · 展信**：红封里是一封写给战神大人的信，点「轻触展信」展开阅读。
- **音乐开关**：右上角随时可以暂停或继续背景音乐；唱片会在播放时慢慢转。
- **小互动**：点击页面空白处会溅起一小簇金色火花；文末「再放一场烟花」可以再放一轮。
- **小屏也完整**：手机、平板和桌面各有排版，横竖屏都可以读完整封信。

## 页面结构

```
.
├─ index.html                 主页面（CSS / JS / SVG 全部内联）
├─ christmas.html             上一版圣诞雪夜页面（保留）
├─ README.md
└─ assets/
   ├─ merry-christmas-mr-lawrence.mp3   本页 BGM
   ├─ happy-birthday.mp3                上一版 BGM
   ├─ preview.png                   README 预览图
   ├─ og-cover.png                  分享封面 1200 × 630
   └─ fonts/                       页面实际用到的字体子集
```

## 素材与版权

- **背景音乐**：坂本龍一（Ryuichi Sakamoto）《Merry Christmas, Mr. Lawrence》。页面使用的是从 Bilibili 视频 [『4K60p·Hi-Res』坂本龍一《圣诞快乐劳伦斯先生》](https://www.bilibili.com/video/BV1oK411q7mp)（UP 主：老treee）提取的音频，转码为 192 kbps MP3，完整 5 分 57 秒，循环播放。音乐版权归原作者及权利人所有；这里仅用于给好友的非商业生日祝福。如果之后要公开传播或商用，请换成自己已获授权的音源（直接替换 `assets/merry-christmas-mr-lawrence.mp3` 即可）。
- **字体**：马善政毛笔楷书（Ma Shan Zheng）、思源宋体（Noto Serif SC）、Cinzel，均为 SIL Open Font License 1.1。页面只保留了实际用到的字形子集，以本地 `woff2` 加载，不向 Google Fonts 发请求。
- **画面**：对联、朱门、灯笼、梅枝、远山、祥云、六枚符印、红封、三层蛋糕、信封和生日信纸，都是手写内联 SVG / CSS；雪花、烟花、彩纸、金粉和全部音效由 Canvas / Web Audio 实时生成。页面没有第三方图片、没有第三方 JS 库、没有 CDN 依赖。

## 技术说明

- `index.html` 为最终页面，CSS、JavaScript、SVG 全部内联；运行时只需要 `assets/` 下的本地音乐和字体，不发起任何外部网络请求。
- 下载整个文件夹后双击 `index.html` 也能打开；但麦克风只在 `https://` 或 `localhost` 下可用，`file://` 下会提示不可用。直接点「许愿 · 吹蜡烛」同样能完成许愿。
- 背景音乐只在用户点击「叩门 · 入岁」后开始播放，符合浏览器的自动播放策略；右上角可随时暂停/继续。
- 倒数按访问时的年份计算到下一个 1 月 1 日；元旦后 7 天内会显示「新岁已至 · 万事胜意」。
- 支持 `prefers-reduced-motion`：开启后页面会减少动画、烟花和彩纸，只保留核心交互。
- 页面不收集任何数据，也不使用 Cookie 或第三方统计。

## 发布

仓库使用 GitHub Pages 从 `main` 分支根目录发布，没有构建步骤。修改 `index.html`（或替换 `assets/` 里的素材）并推送到 `main` 后，Pages 会自动更新。

## 想改成自己的话

页面是单个 `index.html`，用编辑器打开后搜索下面的关键词即可：

| 想改什么 | 搜索关键词 |
| --- | --- |
| 收件人、标题、副标题 | `战神大人`、`hero__name` |
| 对联 | `新年新岁新气象` |
| 击退的六个对象 | `data-evil=` |
| 六只红封的祝福 | `data-env=`、`env__bless` |
| 生日信正文与落款 | `id="letterPaper"`、`致 战神大人` |
| 背景音乐 | `id="bgm"`、替换 `assets/merry-christmas-mr-lawrence.mp3` |
| 背景音乐音量 | `var MUSIC_VOLUME = 0.62;` |
| 入岁按钮提示语 | `叩门 · 入岁` |

## 灵感参考

动笔前翻了一些互动生日页面和 H5 案例，借鉴的是「开门入场 → 逐张拆卡 → 吹蜡烛许愿 → 烟花 + 一封信」这条常见的情绪节奏；画面、文案、符印小游戏和所有代码都是为战神大人重新写的：

- [xiaogaostu/birthday-mobile](https://github.com/xiaogaostu/birthday-mobile)：卡片展开、愿望墙、吹蜡烛与烟花。
- [wulishu395-maker/birthday](https://github.com/wulishu395-maker/birthday)：开门、点蜡烛/吹蜡烛、三波烟花和一封信。
- [Birthdaycake · Awwwards Nominee](https://www.awwwards.com/sites/birthdaycake)：用可交互的虚拟蛋糕作为生日许愿的核心。

## 上一版

上一版是 2026 年圣诞节的雪夜小屋，保留在 [christmas.html](https://cccwwwhhh222.github.io/zh-zihan-birthday/christmas.html)，配乐是公有领域的《生日快乐》钢琴版 `assets/happy-birthday.mp3`。

---

为战神大人而作 · 2026 — 2027
