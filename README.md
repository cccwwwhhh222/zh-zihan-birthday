# 圣诞快乐，生日快乐 · 致战神大人

一个送给战神大人的圣诞生日互动网页：雪夜、圣诞树、礼物、蜡烛、烟花，还有一封只写给你的信。页面里的 `ZHANSHEN` / `Zhanshen` 是「战神大人」的拼音标识。

**在线打开：** https://cccwwwhhh222.github.io/zh-zihan-birthday/

[![圣诞生日夜预览](assets/preview.png)](https://cccwwwhhh222.github.io/zh-zihan-birthday/)

## 可以做些什么

- **推门入场**：点一下「点亮这个夜晚」，雪夜亮起，经典《生日快乐》钢琴曲响起。
- **拆礼物**：树下有三份礼物，每一份都藏着一小段生日祝福。
- **吹蜡烛许愿**：点「吹蜡烛」，或者点麦克风按钮、对着麦克风吹气。蜡烛熄灭后会有烟花和彩纸，并弹出生日祝福。
- **点亮圣诞树**：点树顶的星星或整棵圣诞树，让彩灯快闪一轮。
- **读生日信**：右上角的「生日信」按钮里有一封写给你的信。
- **音乐开关**：右上角可以随时让音乐安静下来。
- **小屏也完整**：手机、平板和桌面各有排版；特别矮的横屏窗口可以点底部的「向下滑」进入场景。

## 技术说明

- 网页由 `index.html` 和一个本地音乐文件 `assets/happy-birthday.mp3` 组成；CSS、JavaScript、SVG 插画均内联，**没有第三方依赖，也没有外部网络请求**。下载整个文件夹后双击 `index.html` 也能打开（麦克风在 `file://` 下可能不可用，用本地服务器或 HTTPS 即可）。
- 页面插画均为内联手绘 SVG；雪花、星星、烟花与彩纸由 Canvas 实时绘制；背景音乐是公有领域的《生日快乐》钢琴录音，循环播放。拆礼物、点圣诞树等交互的小铃铛音效由 Web Audio 合成。
- 麦克风吹蜡烛需要浏览器授权，并且只在 `https://` 或 `localhost` 下可用；不授权也没关系，直接点「吹蜡烛」同样能完成许愿。
- 适配了 `prefers-reduced-motion`（减少动态效果），对话框使用原生 `<dialog>`，入场遮罩打开前页面主体保持 `inert`。

## 本地预览

```powershell
python -m http.server 8787 --directory zh-zihan-birthday
# 然后打开 http://127.0.0.1:8787/
```

## 想改成自己的话

文案、样式与交互都在 `zh-zihan-birthday/index.html` 里，用编辑器搜索即可：

| 想改什么 | 搜索关键词 |
| --- | --- |
| 收件人名字、标题、副标题 | `战神大人` / `hero__lead` |
| 三份礼物的标题与祝福 | `const GIFTS = [` |
| 生日信正文与落款 | `id="letterDialog"` |
| 生日祝福弹窗文案 | `id="wishDialog"` |
| 背景音乐 | 替换 `assets/happy-birthday.mp3` |

`assets/preview.png` 是 README 预览图，`assets/og-cover.png` 是分享到社交平台时的封面图；两者都不参与页面运行。`assets/happy-birthday.mp3` 是页面使用的背景音乐。

## 音乐来源与授权

- 原文件：[Happy Birthday to You.ogg](https://commons.wikimedia.org/wiki/File:Happy_Birthday_to_You.ogg)，Pracchia-78 演奏的钢琴版，作者已将该录音贡献至公有领域（public domain）。
- 页面使用的是它的 MP3 转码版本，裁剪了开头约 3 秒、结尾约 3 秒的静音，并稍微降低了音量。想调背景音乐音量，可在 `index.html` 里搜索 `const VOLUME = 0.76`。

## 发布

仓库使用 GitHub Pages 从 `main` 分支根目录发布，不需要构建步骤。修改 `index.html` 并推送到 `main` 后，Pages 会自动更新。
