<div align="center">

<img src="assets/screenshot.png" alt="ShotPolish" width="820" />

<h1>ShotPolish</h1>

<p><b>Turn raw screenshots into share-ready images.</b><br/>
Gradients, rounded corners, real window frames, multi-shot stacking.<br/>
One HTML file · zero dependencies · nothing ever leaves your browser.</p>

<p>
<a href="https://chasen2040.github.io/shotpolish/"><img src="https://img.shields.io/badge/%E2%96%B6_live_demo-try_it_now-6d5efc?style=for-the-badge" alt="Live demo"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-111?style=for-the-badge" alt="MIT"></a>
</p>

<p>
<img src="https://img.shields.io/badge/dependencies-0-brightgreen" alt="0 deps">
<img src="https://img.shields.io/badge/upload-never-critical" alt="no upload">
<img src="https://img.shields.io/badge/build_step-none-blue" alt="no build">
<img src="https://img.shields.io/badge/single_file-yes-6d5efc" alt="single file">
</p>

<img src="assets/demo.gif" alt="ShotPolish demo" width="760" />

</div>

---

## Why this exists

You took a screenshot. It's 100% correct and 0% shareable. So you open a design tool, drag the image in, fight the canvas, export, and forget where it saved.

ShotPolish is the 3-second version: **paste → pick a gradient → copy**. No account, no upload, no "upgrade to export without watermark". It's a single `index.html` — you can save it, email it, or run it from a USB stick on a plane.

## Features

| | |
|---|---|
| **Instant** | `Ctrl/⌘ + V` to paste, or drop a file. Renders on canvas, no server round-trip. |
| **Beautiful by default** | 14 gradient presets, one-click color match from your own image. |
| **Real window frames** | macOS-style title bar with traffic lights, auto dark/light based on your screenshot. |
| **Stack multiple shots** | Drop up to 6 images — they stack vertically as separate cards. |
| **Aspect presets** | `1:1` `3:4` `4:5` `16:9` `9:16` — ready for X, Instagram, or 小红书 without cropping later. |
| **Export control** | PNG / JPEG / WebP at 1200 / 1600 / 2400 px wide, or copy straight to clipboard. |
| **Truly private** | No analytics, no network requests, no fonts fetched from a CDN. Open DevTools and check. |

## Use it

**Online:** [chasen2040.github.io/shotpolish](https://chasen2040.github.io/shotpolish/)

**Offline:**

```bash
git clone https://github.com/Chasen2040/shotpolish.git
open shotpolish/index.html      # that's it. no npm install.
```

Double-clicking the file works too — there is no build step, no bundler, no dependency.

## Shortcuts

| Key | Action |
|---|---|
| `Ctrl` / `⌘` + `V` | Paste image from clipboard |
| `Ctrl` / `⌘` + `S` | Download |
| `←` / `→` | Cycle aspect ratio |

## FAQ

**Does it really not upload anything?**
Correct. `index.html` has zero `fetch`/`XHR` calls and loads no external assets — the favicon is an inline SVG, the fonts are your system fonts. Airplane mode is a valid way to use it.

**Can I use it commercially / white-label it?**
MIT. Fork it, rename it, ship it. The corner watermark is one toggle away from gone.

**Why no React / Vue / Tailwind?**
Because then it wouldn't be one file you can email to a designer who doesn't have Node installed.

**Why do exported images still look sharp?**
Rendering happens at your chosen output width, not at the preview size — the canvas is re-drawn at full resolution before export.

---

## 中文说明

<div align="center"><img src="assets/demo.gif" alt="演示" width="700" /></div>

**把随手截的图，变成能直接发出去的图。**

粘贴 → 选个渐变 → 复制。就这么三步。

- **一个 HTML 文件**，零依赖、零构建，双击就能用，断网也能用
- **完全本地**：图片不上传、不联网、没有统计脚本，F12 一看便知
- **14 套渐变**，还能一键从你的截图里取主色
- **macOS 风格窗口栏**，深色截图自动配深色标题栏
- **多图竖向拼接**（最多 6 张），做教程、做对比图很省事
- **画幅预设** 1:1 / 3:4 / 4:5 / 16:9 / 9:16，小红书、公众号、X 一次到位
- 导出 PNG / JPEG / WebP，1200 / 1600 / 2400 宽度，或直接复制进剪贴板

> 为什么要做这个？因为截图明明是给别人看的，却总要先过一遍设计软件。这个工具就是那中间被省掉的三分钟。

**在线使用：** <https://chasen2040.github.io/shotpolish/>

---

<div align="center">

If this saved you three minutes, a ⭐ costs you one second.

<img src="https://img.shields.io/github/stars/Chasen2040/shotpolish?style=social" alt="stars">

</div>
