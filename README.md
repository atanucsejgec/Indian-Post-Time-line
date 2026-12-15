<p align="center">
  <img src="docs/hero.svg" alt="India Post Timeline: 45 dated milestones of India Post from 1965 to 2024 in nine colour-coded categories. The timeline scrolls from the 1965 Philatelic Deposit Account to the Post Office Act enforced in 2024; the Banking filter leaves the six banking milestones; then a generated quiz asks when Speed Post was launched and 1 August 1986 is picked and turns green" width="100%">
</p>

<div align="center">

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Events](https://img.shields.io/badge/Events-45-F5A623?style=for-the-badge)](https://atanu.tech/Indian-Post-Time-line/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**India Post Timeline: 45 milestones of India Post from 1965 to 2024 on one page — colour-coded, filterable and searchable, with the links between events, a self-generating quiz and a printable PDF**

<a href="https://atanu.tech/Indian-Post-Time-line/"><img src="docs/website.svg" alt="Open the India Post Timeline" width="266"></a>

[🌐 Open Timeline](https://atanu.tech/Indian-Post-Time-line/) • [🐛 Report Bug](https://github.com/atanucsejgec/Indian-Post-Time-line/issues/new) • [💡 Request Feature](https://github.com/atanucsejgec/Indian-Post-Time-line/issues/new)

</div>

---

## ✨ Features

### 🗓️ 45 milestones, 1965 → 2024

<p align="center"><img src="docs/span.svg" alt="All 45 events on a 1965 to 2024 axis, one dot each, coloured by category: Postal 11, Digital 9, Savings 7, Banking 6, Admin 4, Speed Post 3, Discontinued 3, Insurance 1 and Milestone 1, with the PIN Code, Speed Post, IPPB and the Post Office Act marked" width="100%"></p>

### 🔗 Patterns that help you remember

<p align="center"><img src="docs/links.svg" alt="Four of the eleven connection groups: Independence Day launches, April 1 launches, August 1 launches and services discontinued, each with its real events and dates" width="100%"></p>

### 🧰 In detail

| Feature | What it does |
|---|---|
| 🗓️ **Timeline** | 45 dated events, oldest to newest, on an alternating left/right timeline |
| 🎨 **9 categories** | Savings, Postal, Speed Post, Digital, Banking, Insurance, Admin, Discontinued, Milestone — each with its own colour |
| 🔘 **Filters** | One tap shows a single category |
| 🔍 **Search** | Find events by name, date or service |
| 🔗 **Connections** | 11 groups that link events — same launch date (15 Aug, 1 Apr, 1 Aug), Speed Post services, money transfer, digital, ATM & banking, savings schemes, discontinued services, laws, parcel & logistics |
| 🧠 **Quiz Me** | 20 questions generated from the events: "When was X launched?" and "What happened on this date?" |
| ⬇️ **Download PDF** | Print the whole timeline or save it as a PDF |

---

## 📲 Setup

Nothing to install — open **[atanu.tech/Indian-Post-Time-line](https://atanu.tech/Indian-Post-Time-line/)**.

To run your own copy:

```bash
git clone https://github.com/atanucsejgec/Indian-Post-Time-line.git
cd Indian-Post-Time-line
```

Then open `index.html` in a browser. One file, no build step.

---

## 🚀 How to Use

1. Scroll the timeline from **1965** to **2024**
2. Tap a **category** (Savings, Banking, Digital…) to see only those events — **All** brings them back
3. Type in **search** to find an event, a year or a service
4. Read **Similarities & Connections** to remember events in groups
5. Tap **🧠 Quiz Me** for a 20-question quiz built from the timeline
6. Tap **⬇ Download PDF** to print it or save it

### ➕ Adding an event

Events are one array in `index.html`:

```js
{ date: "1 Aug 1986", sortDate: "1986-08-01", title: "Speed Post Service launched", category: "speed" }
```

`sortDate` keeps the order; `category` is one of `savings`, `postal`, `speed`, `digital`, `banking`, `insurance`, `admin`, `discontinued`, `milestone`. The quiz picks the new event up automatically.

---

## 🏗️ Tech Stack

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=html,css,js&theme=dark)](https://skillicons.dev)

</div>

A single HTML page with plain CSS and vanilla JavaScript. The PDF uses the browser's own print dialog.

---

## 🏛️ Architecture

```mermaid
flowchart LR
    E[events array<br/>45 milestones] --> T[Timeline<br/>sorted by date]
    E --> F[Filters & search]
    E --> Q[Quiz Me<br/>20 generated questions]
    T --> P[Download PDF<br/>window.print]
    F --> T
```

---

## 📁 Project Structure

```text
Indian-Post-Time-line/
├── index.html   # timeline, filters, search, connections, quiz and print styles
├── LICENSE
└── docs/        # README pictures (animated SVG)
```

---

## ❓ FAQ

**Is this the full history of India Post?**
No — India Post goes back to 1854. This timeline covers 45 milestones from 1965 to 2024 that are useful for departmental exams.

**Are the quiz questions fixed?**
No. Each time you start, it builds 20 new questions from the events and shuffles the options.

**Can I print it?**
Yes — **Download PDF** opens the print dialog; choose *Save as PDF* or a printer.

---

## 👨‍💻 Developer

<div align="center">

**Atanu Biswas**

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/atanucsejgec)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/atanu-biswas-58aa0b28b/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/atanubiswas7450/)

</div>

---

## 👥 Contributors

<div align="center">

[![Contributors](https://contrib.rocks/image?repo=atanucsejgec/Indian-Post-Time-line)](https://github.com/atanucsejgec/Indian-Post-Time-line/graphs/contributors)

</div>

---

## 📄 License

Released under the [MIT License](LICENSE).

---

<div align="center">

⭐ If this helps you revise, please star the repository! ⭐

[🌐 Open Timeline](https://atanu.tech/Indian-Post-Time-line/) • [🐛 Report Bug](https://github.com/atanucsejgec/Indian-Post-Time-line/issues/new)

</div>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1A1A2E,50:0F3460,100:F5A623&height=120&section=footer&animation=fadeIn" width="100%"/>
</p>
