# ZeroReel

**Paste a table. Get a 60fps video. No AI involved.**

Runs in your browser · No render bill · MIT

[Live](https://benbench.com/tools/zeroreel/) · [中文](./README.zh-CN.md) · [Agent SKILL.md](./SKILL.md)

You don't need a model to move a bar chart. ZeroReel draws your Markdown or CSV on a canvas, records it, and hands you a video. Plain code does the drawing, so there is no step where a number can get made up.

## What you get

- **12 templates:** bars, podium, bento grid, donut, timeline, growth curve, lollipop, score matrix, waterfall, radar, spotlight table, and head-to-head.
- **3 sizes:** 1080×1920, 1920×1080, 1080×1080.
- **4 themes**, your own logo, and sound effects synthesized in the browser.
- **MP4 or WebM**, depending on what your browser can record, plus a cover PNG.

Export runs in real time. An 8-second clip takes about 8 seconds.

## Teach your AI to stop drawing charts

Click **Copy the AI Skill** and paste it into ChatGPT, Claude, Gemini, or Cursor. It tells your AI how to build the Skill. Next time you ask for a chart, you get a link like this:

```text
https://benbench.com/tools/zeroreel/?tpl=bars&aspect=9:16&theme=obsidian&lower=1&title=Cost+per+task&sub=&source=&data=Model+A|$3.80|xhigh;Model+B|$1.14|max
```

You open it, check it, and export.

**Install once. New templates show up on their own.** The Skill doesn't store the template list. It reads [`templates.txt`](./templates.txt) from the live site every time it runs, so a template we add today is there the next time you ask. Your AI needs web access for that. Without it, the Skill falls back to the 12 it was installed with.

Adding a template? Update `templates.txt` in the same commit.

## Run it

It's one HTML file. Open `index.html`, or:

```bash
npx serve .
```

## Good to know

- Up to 8 rows. Head-to-head uses the first two.
- In CSV, write `1280` or `"1,280"`. Without quotes, a comma can be read as a new column.
- Editing and exporting upload nothing. Share and Skill links carry your table in the URL, so keep private numbers out of them.

## The other half

ZeroReel skips AI. [BurnAutopsy](https://benbench.com/tools/burnautopsy/) shows you where the AI money went when you didn't.

## License

MIT © Ben's Workbench ([benbench.com](https://benbench.com))
