# 🌍 WorldTime

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Single File](https://img.shields.io/badge/Single_File-HTML-4CAF50?style=for-the-badge)
![No Build](https://img.shields.io/badge/No-Build_Step-4CAF50?style=for-the-badge)
![No Dependencies](https://img.shields.io/badge/Zero-Dependencies-4CAF50?style=for-the-badge)
![IANA TZ](https://img.shields.io/badge/Time_Zone-IANA_Database-8B5CF6?style=for-the-badge)
![No Hard-Coded Offsets](https://img.shields.io/badge/Offsets-Never_Hard--Coded-22C55E?style=for-the-badge)
![Sweden Focus](https://img.shields.io/badge/Focus-Sweden_🇸🇪-006AA7?style=for-the-badge)

**A Sweden-focused world clock, time zone converter, and meeting planner.**

*Stockholm is the default location — every worldwide feature still works.*

[🚀 Run It](#-run-it) • [✨ Features](#-features) • [🧠 How Time Works](#-how-time-is-calculated) • [🎨 Customize](#-customize)

</div>

---

## 📖 Overview

**WorldTime** is a **Sweden-focused world clock, time zone converter, and meeting planner**.

### Core Idea

> **One static file. Real time zone math.**
>
> **No build step. No dependencies. No hard-coded UTC offsets.**
>
> **Stockholm is the default — but every worldwide feature still works.**

### The Features at a Glance

```mermaid
flowchart LR
    Home["🏠 Home<br/>Stockholm clock<br/>converter"] --> Sweden["🇸🇪 Sweden Time<br/>season · sun · holidays<br/>12 cities"]
    Home --> World["🌍 World Clock<br/>add · remove<br/>reorder · favorite"]
    Home --> Planner["📅 Meeting Planner<br/>any cities · any date<br/>working hours · overlap"]
    Home --> Zones["🕐 Time Zones<br/>search by city<br/>country · IANA · offset"]
    Home --> Extras["⚙️ Extras<br/>12/24-hour · theme<br/>keyboard · responsive"]

    style Home fill:#61DAFB,color:#000
    style Sweden fill:#006AA7,color:#fff
    style World fill:#8B5CF6,color:#fff
    style Planner fill:#FFB454,color:#000
    style Zones fill:#22C55E,color:#fff
    style Extras fill:#FF6B6B,color:#fff
```

---

## 🚀 Run It

### 🖥️ Locally

**Open `index.html`** in any modern browser.

### 🌐 Hosting

**Upload `index.html` to any static host:**

- **GitHub Pages**
- **Netlify**
- **Cloudflare Pages**
- **S3**
- **A plain web server**

> 💡 **Fonts (Inter) load from Google Fonts and fall back to system fonts if offline.**

---

## ✨ Features

<div align="center">

| 🏠 Home | 🇸🇪 Sweden Time |
|:---:|:---:|
| **Large live Stockholm clock** *(weekday · date · UTC offset · CET/CEST · summer or winter time)* · **converter** that starts at **Stockholm → Phnom Penh** · **swap · reset · copy · share · recent conversions · ten quick destination buttons** | **Current Stockholm time** · **season** · **sunrise and sunset** · **next daylight saving change** · **public holidays** · **twelve Swedish cities with live clocks** · **shortcuts such as Sweden → Cambodia and CET → UTC** |
| **🌍 World Clock** | **📅 Meeting Planner** |
| **Live clocks** · **add · remove · reorder · favorite cities** · **saved in the browser** | **Compare any cities for a chosen date and time** · **custom working hours** *(default Mon–Fri, 09:00–17:00)* · **green / yellow / red hour strips** · **overlap detection** · **suggested slots** · **copyable schedule** |
| **🕐 Time Zones** | **⚙️ Extras** |
| **Search by city · country · IANA name** *(e.g. `Europe/London`)* **· or offset** *(e.g. `UTC+07:00`)* | **12/24-hour switch** · **light and dark theme** · **keyboard-friendly controls** · **responsive layout** |

</div>

---

## 🧠 How Time Is Calculated

> **This is what makes WorldTime trustworthy.**

<div align="center">

| Principle | Implementation |
|:---------:|---------------|
| **🌐 `Intl` API + IANA database** | **All conversions use the browser's `Intl` API and the IANA time zone database** — **no UTC offsets are hard-coded** |
| **⏰ DST gaps and overlaps detected** | **Daylight saving gaps and repeated hours are detected** — **the converter shows a note and explains how the time was resolved** |
| **🇸🇪 Sweden DST scan** | **The next Sweden daylight saving change is found by scanning offsets from `Europe/Stockholm`** |
| **🌅 Sunrise and sunset** | **Calculated for Stockholm** *(59.3293 N, 18.0686 E)* **with a standard solar algorithm** |
| **🎉 Swedish holidays** | **Calculated from Swedish holiday rules, including Easter** — **eves such as Midsummer and Christmas are marked as de facto holidays** |

</div>

### The Time Pipeline

```mermaid
flowchart LR
    Input["🕐 Input<br/>city · date · time"] --> Intl["🌐 Intl API<br/>IANA database"]
    Intl --> Parts["📦 formatToParts<br/>structured output"]
    Parts --> DST["⏰ DST detection<br/>gaps · overlaps"]
    DST --> Output["✅ Resolved time<br/>+ explanation"]

    style Input fill:#61DAFB,color:#000
    style Intl fill:#8B5CF6,color:#fff
    style Parts fill:#FFB454,color:#000
    style DST fill:#FF6B6B,color:#fff
    style Output fill:#22C55E,color:#fff
```

> ✅ **Because offsets are never hard-coded, time zone rules stay correct as the IANA database updates.**

---

## 🏗️ Architecture

### System Overview

```mermaid
flowchart TB
    subgraph FILE["📄 index.html — The Entire App"]
        direction TB

        subgraph UI["🖥️ UI Sections"]
            Home["Home<br/>Stockholm clock<br/>converter"]
            Sweden["Sweden Time<br/>season · sun<br/>holidays · 12 cities"]
            World["World Clock<br/>add · remove<br/>reorder · favorite"]
            Planner["Meeting Planner<br/>working hours<br/>overlap detection"]
            Zones["Time Zones<br/>search"]
        end

        subgraph LOGIC["⚙️ Logic"]
            TZ["Time zone math<br/>Intl · IANA"]
            DST["DST handling<br/>gaps · overlaps"]
            Sun["Sunrise / sunset<br/>solar algorithm"]
            Holidays["Swedish holidays<br/>including Easter"]
        end

        subgraph STATE["💾 State"]
            LS[("localStorage<br/>wt2_* keys")]
        end

        subgraph CONFIG["🎨 Config"]
            RAW["RAW city list<br/>City|Country|IANA zone"]
            CSSVars["CSS variables<br/>colors"]
            SEO["Title · meta tags<br/>JSON-LD"]
        end
    end

    UI --> LOGIC
    LOGIC --> STATE
    CONFIG --> UI

    style FILE fill:#1e293b,color:#fff
    style UI fill:#61DAFB,color:#000
    style LOGIC fill:#8B5CF6,color:#fff
    style STATE fill:#316192,color:#fff
    style CONFIG fill:#22C55E,color:#fff
```

### Design Principles

<div align="center">

| Principle | Implementation |
|:---------:|---------------|
| **📄 One file, zero dependencies** | **The whole app is `index.html`** — **no build step, no bundler, no server** |
| **🌐 Real time zone data** | **The browser's `Intl` API and IANA database** — **no hard-coded UTC offsets** |
| **⏰ DST is handled honestly** | **Gaps and overlaps are detected and explained** — **never silently guessed** |
| **🇸🇪 Sweden is the default, not the limit** | **Every worldwide feature still works** — **Stockholm is simply the starting point** |
| **💾 Local persistence** | **Theme, settings, favorites, cities, and recent conversions** stored under `wt2_*` keys — **nothing sent to a server** |
| **🎨 Everything is customizable** | **Cities, colors, defaults, and SEO** — **all editable in one file** |
| **📱 Keyboard-friendly and responsive** | **Accessible controls** · **responsive layout** · **light and dark themes** |

</div>

---

## 💾 Data Stored in the Browser

> **Theme, 12/24-hour setting, favorites, world clock cities, planner cities, and recent conversions are saved in `localStorage` under keys starting with `wt2_`.**

> 🔒 **Nothing is sent to a server.**

---

## 🎨 Customize

**Everything is in `index.html`.**

<div align="center">

| What to Change | Where |
|:--------------:|-------|
| **🏙️ Cities** | **Edit the `RAW` string near the top of the script** — **format: `City|Country|IANA zone;`** |
| **🎨 Colors** | **Edit the CSS variables at the top of the `<style>` block** |
| **🔄 Default conversion** | **Edit the `#cFrom` and `#cTo` values in `init()` and the reset handler** |
| **🔍 SEO** | **Edit the `<title>`, meta tags, and JSON-LD block in `<head>`** |

</div>

---

## 🌐 Browser Support

**Current versions of:**

- **Chrome**
- **Edge**
- **Firefox**
- **Safari**

> ⚠️ **Requires `Intl.DateTimeFormat` with `formatToParts` and time zone support.**

---

## ⚠️ Notes

<div align="center">

| Note | Details |
|:----:|---------|
| **🖼️ Social preview images and canonical URLs** | **Need your own domain** — **add `og:image` and `<link rel="canonical">` once you host the site** |
| **🌐 Time zone data source** | **Comes from the visitor's browser** — **very old browsers may have outdated rules** |

</div>

---

## 🗺️ Roadmap

### ✅ Current

- [x] Single static file with no build step and no dependencies
- [x] Sweden-focused design with Stockholm as default
- [x] **Home** — live Stockholm clock with weekday, date, UTC offset, CET/CEST, and summer or winter time
- [x] **Converter** starting at Stockholm → Phnom Penh with swap, reset, copy, and share
- [x] **Recent conversions** and ten quick destination buttons
- [x] **Sweden Time** — current time, season, sunrise and sunset, next DST change, public holidays, twelve Swedish cities with live clocks
- [x] **Shortcuts** such as Sweden → Cambodia and CET → UTC
- [x] **World Clock** — live clocks, add, remove, reorder, and favorite cities
- [x] **Meeting Planner** — compare cities for any date and time, custom working hours, color-coded hour strips, overlap detection, suggested slots, and a copyable schedule
- [x] **Time Zones** — search by city, country, IANA name, or offset
- [x] **12/24-hour switch**
- [x] **Light and dark theme**
- [x] **Keyboard-friendly controls**
- [x] **Responsive layout**
- [x] **All conversions use the `Intl` API and IANA database** — no hard-coded UTC offsets
- [x] **DST gaps and overlaps detected and explained**
- [x] **Next Sweden DST change found by scanning `Europe/Stockholm` offsets**
- [x] **Sunrise and sunset** via a standard solar algorithm for Stockholm
- [x] **Swedish public holidays** including Easter and de facto holiday eves
- [x] **Local persistence** under `wt2_*` keys
- [x] **Nothing sent to a server**
- [x] **All cities, colors, defaults, and SEO editable in one file**
- [x] **Graceful offline fallback for fonts**
- [x] **Hostable on any static host**

### 🔜 Future Ideas

- [ ] **Additional Swedish cities** — the `RAW` list is easy to extend
- [ ] **Multiple default conversion pairs** — saved presets
- [ ] **Additional languages** — bilingual UI
- [ ] **Export planner schedules** — .ics or PDF
- [ ] **Calendar integration** — add suggested slots to a calendar
- [ ] **Timezone abbreviations toggle** — show only IANA names, only abbreviations, or both
- [ ] **Sunrise and sunset for cities beyond Stockholm**
- [ ] **Historical and future DST preview** — for planning months ahead
- [ ] **PWA support** — install and use offline
- [ ] **Custom domain SEO setup** — `og:image`, `<link rel="canonical">`, sitemap

---

## 🤝 Contributing

Contributions are welcome. Please:

1. Fork the repository
2. **Never hard-code a UTC offset** — always use the `Intl` API and IANA database
3. **Handle DST gaps and overlaps explicitly** — never silently guess
4. **Keep it single-file** — no build step, no bundler, no dependencies
5. **Keep Stockholm as the default without limiting worldwide features**
6. **Preserve local-only persistence** — nothing sent to a server
7. **Keep the customization points editable** — `RAW` cities, CSS variables, defaults, and SEO
8. **Test on Chrome, Edge, Firefox, and Safari** before submitting
9. Submit a Pull Request

### Guidelines

- **Never add a required backend**
- **Never ship a hard-coded offset**
- **Never silently resolve a DST gap**
- **Never break `localStorage` compatibility** without a migration path
- **Never present a stub as a feature**

---

## 📜 License

MIT — see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments

- **The IANA time zone database** — for keeping the world's clocks honest
- **The `Intl` API** — for making time zone math approachable in the browser
- **Every meeting that ever started an hour late because of a DST mistake** — this one's for you

---

<div align="center">

### 🌍 CONVERT. COMPARE. PLAN.

**A Sweden-focused world clock, time zone converter, and meeting planner.**

**One static file. Real IANA time zone data. No hard-coded offsets.**

<br>

> 🇸🇪 **Stockholm is the default — but every worldwide feature still works.**

<br>

⭐ If WorldTime kept your meetings on schedule, consider giving it a star.

<br>

[⬆ Back to Top](#-worldtime)

</div>
