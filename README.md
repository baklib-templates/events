# Baklib CMS — Events theme

[简体中文](README.zh-CN.md) | English

This is an events site (identifier `events`, scope cms). Use it for conferences, sessions, speakers, and materials. Skip it for a job board or a knowledge base.

| File | Read it to learn |
| --- | --- |
| [docs/README.md](docs/README.md) | Index of the docs |
| [docs/overview.md](docs/overview.md) | What it is, and when to use it |
| [docs/structure.md](docs/structure.md) | Event pages and the three body styles |
| [docs/schema.md](docs/schema.md) | Field ids, and which ones are writable |
| [docs/usage.md](docs/usage.md) | How to set the site up |
| [docs/activation.yml](docs/activation.yml) | Get-started arrangement recipe |

A lightweight **events / conferences / webinars** theme for Baklib-powered sites. It ships with event schedule categorization, speaker showcases, slide/resource downloads, related news updates, and Tailwind CSS–based styling.

Template Git URL: https://github.com/baklib-templates/events

---

## Features

Repository Layout

| Path                          | Purpose                                                         |
| ----------------------------- | --------------------------------------------------------------- |
| `templates/`                  | Page templates                                                  |
| `snippets/`                   | Partials / Snippets                                             |
| `layout/`                     | `theme.liquid` site shell                                       |
| `config/settings_schema.json` | Theme settings schema                                           |
| `locales/`                    | UI strings (`*.json`) and schema translations (`*.schema.json`) |
| `seeds/`                      | Sample site and pages (default **English**)                     |
| `assets/`                     | Built CSS/JS                                                    |
| `src/`                        | Source for Tailwind and JS                                      |

---

- **Home**: events directory / index (`templates/index.liquid`) supporting schedule categories, status filters (upcoming, past, recent), search, and tags.
- **Channel**: detailed schedule/event track page (`templates/channel.liquid`) showing track details, timetable, speakers, resources, and news.
- **Article** (`templates/page.article.liquid`): news article page for event updates.
- **Asset** (`templates/page.asset.liquid`): slides and materials download page.
- **Person** (`templates/page.person.liquid`): speaker bio and profile page.
- **Search** (`templates/search.liquid`), **tag listing** (`templates/tag.liquid`).

---

## Preview

|                 Home (Events Index)                  |                 Cover (Thumbnail)                  |
| :--------------------------------------------------: | :------------------------------------------------: |
|      ![Home](assets/images/theme/en/index.png)       |     ![Cover](assets/images/theme/en/cover.png)     |
|                   **Article Page**                   |                  **Speaker Page**                  |
|  ![Article](assets/images/theme/en/page.article.png) | ![Speaker](assets/images/theme/en/page.person.png) |

---

## Installation

Find "Events" in the Baklib template marketplace, click install, and it's done.

|                 1. Select and Install Theme                 |                    2. Conference Structure Configuration                     |                 3. Conference / Event Settings                  |
| :---------------------------------------------------------: | :--------------------------------------------------------------------------: | :-------------------------------------------------------------: |
| ![Install Theme](assets/images/guides/001_site-install.png) | ![Event Structure](assets/images/guides/002_event-structure.png) | ![Event Settings](assets/images/guides/003_event-settings.png) |

---

## Other Documents

- Chinese Overview: [README.zh-CN.md](./README.zh-CN.md)
- Theme Help: [www.baklib.ai/themes](https://www.baklib.ai/themes/events)
