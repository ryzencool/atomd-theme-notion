# Notion for atomd

[简体中文](README.zh-CN.md)

Notion-style: warm off-white ground, brown-grey ink and a quiet blue accent.

![Notion, light](previews/light.png)

![Notion, dark](previews/dark.png)

## Install

In atomd, open **Settings → Community plugins**, find **Notion theme** and choose **Install**. Then pick **Notion** under **Settings → Appearance → Theme**. It follows the system's light and dark mode.

A theme only changes colours and the window frame (sidebar, tab bar, page cards). It runs no code and asks for no permissions.

## Manual installation

1. Download `plugin.nshpkg` from [Releases](https://github.com/ryzencool/atomd-theme-notion/releases/latest).
2. In **Settings → Community plugins**, turn on **Developer mode** and install the file.

## Make your own

Copy this repository, change `themes/notion.json` (the keys are in the [theming guide](https://atomd.ai/docs/dev/theming)), and give the plugin its own `id` in `manifest.json` and `nsh.json`.

## License

MIT
