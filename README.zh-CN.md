# ZeroReel

**贴一张表，出一条 60fps 视频。全程没有 AI。**

浏览器里跑 · 没有渲染账单 · MIT

[在线使用](https://benbench.com/tools/zeroreel/) · [English](./README.md) · [Agent SKILL.md](./SKILL.md)

让柱状图动起来，真用不着大模型。ZeroReel 把你的 Markdown 或 CSV 画到 Canvas 上，录下来，交给你一条视频。画图的是普通代码，没有哪一步能编出一个数字来。

## 有什么

- **12 套模板**：柱状对比、领奖台、指标网格、环形占比、时间轴、增长曲线、棒棒糖图、评分表、瀑布图、雷达图、聚光灯扫表、双人对决。
- **3 种画幅**：1080×1920、1920×1080、1080×1080。
- **4 套配色**，可以加自己的 Logo，音效由浏览器现场合成。
- **MP4 或 WebM**，看你的浏览器支持录哪种，另可导出封面 PNG。

导出是实时录制，8 秒的视频大约录 8 秒。

## 教你的 AI 别再画图表了

点 **复制这个 AI Skill**，贴给 ChatGPT、Claude、Gemini 或 Cursor。这段话会教 AI 怎么建 Skill。下次你要图表，它就给你写一条这样的链接：

```text
https://benbench.com/tools/zeroreel/?tpl=bars&aspect=9:16&theme=obsidian&lower=1&title=Cost+per+task&sub=&source=&data=Model+A|$3.80|xhigh;Model+B|$1.14|max
```

你打开、看一眼、导出。

**装一次，新模板自己会来。** Skill 里不存模板清单，而是每次干活前去线上读 [`templates.txt`](./templates.txt)。今天上的新模板，下次要图时就能用。前提是你的 AI 能联网；不能联网，就用安装时自带的 12 套。

要加新模板？同一次提交里记得更新 `templates.txt`。

## 怎么跑

就一个 HTML 文件，直接打开 `index.html`，或者：

```bash
npx serve .
```

## 用之前知道一下

- 最多 8 行，双人对决只用前两行。
- CSV 里写 `1280` 或 `"1,280"`。不加引号，逗号可能会被当成新的一列。
- 编辑和导出不上传任何东西。分享链接和 Skill 链接会把表格写进网址，机密数字别放进去。

## 另一半

ZeroReel 不用 AI。用了 AI 的那些钱烧在哪，去问 [BurnAutopsy](https://benbench.com/tools/burnautopsy/)。

## 许可证

MIT © Ben's Workbench（[benbench.com](https://benbench.com)）
