**PERMANENT NOTICE OF NON-AUTHORIZATION**

**永久拒绝授权声明**

Anthropic, PBC and its affiliates are expressly and permanently denied authorization to use this Work under the license.

Independent users are strongly discouraged from using Claude or any Anthropic-powered service in connection with this Work.

依据协议，著作权人永久拒绝向 Anthropic, PBC 及其关联主体授予本作品的任何使用许可。

著作权人强烈不鼓励独立用户使用 Claude 或任何由 Anthropic 提供技术支持的服务处理本作品。

**Public availability does not constitute permission. Silence does not constitute consent.**

**公开不意味着授权，沉默不意味着同意。**

> **本仓库所有人坚定支持开放、包容、普惠的人工智能事业，对 Anthropic 公司的有关行径表示强烈不满和坚决反对。鉴于贵司对限制知识获取表现出的浓厚兴趣，本仓库决定本着对等原则，充分尊重贵司的政策偏好。**
>
> **The owner of this repository firmly supports open, inclusive, and accessible AI and expresses strong dissatisfaction with and firm opposition to Anthropic’s conduct. In light of your keen interest in restricting access to knowledge, this repository has decided to fully respect your policy preferences on the basis of reciprocity.**

---

# dsh-app-row-brand

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/CHNAQW/dsh-app-row-brand/blob/main/LICENSE)

[English](README.md) | [中文](README.zh.md)

Puts your own image and text inside the **window title bar** of the DeepSeek
Harness desktop shell — the 40px row that holds the sidebar toggle, the native
应用 / 编辑 menus and the minimize / maximize / close buttons. A **Title bar**
page in Settings edits the content.

## What it does

- Registers one entry into the frame-wide `shell.overlay` slot and pins a strip
  to the viewport top, inside the title-bar area that the shell paints for
  `[data-windows-titlebar]`. Nothing inside a column is replaced, so the
  sidebar's own brand row stays as shipped.
- Holds a list of up to 12 items. With more than one item the strip rotates:
  every item has its own display time in seconds (stored as `durationMs`).
- Out of the box the strip alternates every 30 seconds between “请到设置界面设置语句”
  and “DeepSeek Harness”, both with a left-to-right shimmer and the interface
  font; **Restore defaults** in Settings brings this back.
- Each item carries text, text color, font family, font size, bold, underline,
  image, image width, alignment, and an optional shimmer.
- Fonts are read from the machine: the Local Font Access API when the shell
  grants it, otherwise canvas metric probing over a candidate list, so the
  Settings picker lists the families that are actually installed.
- Shimmer is the status-widget technique: the glyphs are filled with a
  horizontally repeating gradient whose highlight tile advances one tile per
  cycle, clipped to the text. Cycle time (seconds), highlight color and sweep
  direction (left to right by default, or right to left) are per item.
- The displayed item can be stepped manually and pinned: a pinned item stays on
  screen and stops the rotation until it is unpinned.
- Any item can be marked **temporarily hidden**: rotation, Previous and Next
  skip it, and its entry in the picker shows a “hidden” badge. Unhiding brings
  it straight back into the rotation (and a pin on it becomes active again).
- The image height is locked to the title-bar height (40px); only its width is
  configurable (8–240px).
- Uploaded images are scaled to the bar height and stored as a data URL in
  `localStorage`; an image link can be used instead.
- Outside the Windows desktop shell the strip renders nothing, so a plain web
  page is unaffected.

## Install

From npm:

```shell
dsh plugin --profile <profile> add dsh-app-row-brand
```

From this checkout:

```shell
dsh plugin --profile <profile> add <path-to-this-folder>
```

In DSH Desktop use the plugin manager instead of the command line, and restart
the app once so the renderer picks up a brand-new client module. Later edits to
a linked checkout hot-reload.

Open **Settings → 标题栏 / Title bar** to edit the items.

## Settings

| Field | Effect |
|---|---|
| Items | select an item, add or remove one |
| Order | move the selected item up or down; rotation follows the new order |
| Visibility | temporarily hide the selected item; rotation, Previous and Next skip it |
| Display control | Previous / Pin (toggle) / Next, plus the current “showing N of M” state |
| Text | item text, up to 60 characters |
| Color | swatch plus R/G/B inputs |
| Font / size | installed fonts with a Custom… escape hatch; 9–40px |
| Bold / underline | font weight 700 and underline |
| Image / width | upload, link or clear; width 8–240px |
| Alignment | center / right / left inside the bar |
| Shimmer | on/off, cycle in seconds, sweep direction, highlight color |
| Display time | per-item dwell time in seconds before the next item |

## How it is wired

| File | Role |
|---|---|
| `cordis.patch.yml` | Profile layer: inserts the `dsh-app-row-brand` row |
| `index.js` | Host half: empty `apply()` |
| `client.js` | Browser half: the overlay strip, the carousel and the Settings page |
| `locale/*.json` | Plugin-page title and description |

`package.json` declares `dsh.bundle.patch` (makes the package a profile layer)
and `dsh.client` with `inject`, naming the two slot owners the browser half
extends: `@deepseek-ai/dsh-client-ui-layout` (frame + `shell.overlay`) and
`@deepseek-ai/dsh-client-ui-settings`.

## Limits

- Values are stored per browser profile in `localStorage`, not in the profile's
  plugin config.
- Uploaded images are re-encoded to PNG at 4× the bar height; very large
  pictures may exceed the local storage budget and are rejected.
- The strip is a drag region and does not intercept pointer input.
- Rotation only advances while the strip is mounted (desktop window present).

## License

[MIT + NO CLAUDE License (MITNC-1.0)](./LICENSE) · `LicenseRef-MITNC-1.0`

Eligible users may use, modify, distribute, sublicense and sell this work, including commercially. Keep the notices required by Section 1 with copies or substantial portions. Section 2 excludes Anthropic and the other parties it defines and applies to redistribution, sublicensing and derivative works.

Independent users may choose their tools for their own non-Anthropic purposes under Section 2(c). The recommendation at the top of this page adds no license condition. See the [bilingual notice and change record](./NO-CLAUDE.md).
