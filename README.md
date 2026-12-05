<div align="center">

# 🎭 Curitiba em Foco: Cultural Agenda

### Everything happening in Curitiba in one place, updated automatically all day.

Movies in theaters, exhibitions, concerts, theater, park events and public programming, scraped from official cultural sources and published as a free website **and** a free JSON API, with zero servers.

[![Live site](https://img.shields.io/badge/▶_Live_site-zaysauro.github.io-8B5CF6?style=for-the-badge)](https://zaysauro.github.io/agenda-cultural-api/)
[![JSON API](https://img.shields.io/badge/API-agenda.json-0EA5E9?style=for-the-badge)](https://zaysauro.github.io/agenda-cultural-api/agenda.json)

[![Python](https://img.shields.io/badge/Python-BeautifulSoup-3776AB?style=flat-square&logo=python&logoColor=white)](scraper)
[![GitHub Actions](https://img.shields.io/badge/updates-GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)](.github/workflows)
[![GitHub Pages](https://img.shields.io/badge/hosted_on-GitHub_Pages-222222?style=flat-square&logo=githubpages)](docs)

</div>

---

## ✨ What it does

- 🗓️ **One agenda for the whole city:** culture, music, theater and circus, dance, literature, visual arts, heritage, festivals, courses and workshops
- 🎬 **What's showing:** current film listings from local cinemas
- 🔎 **Filters that matter:** *Today*, *Tomorrow*, *Weekend*, *Next 7 days*, plus search and an event calendar
- 📰 **Blog section** with posts about the city's cultural scene
- 🤖 **Fully automated:** GitHub Actions run the scrapers on a schedule and commit fresh data
- 🆓 **Free forever:** static site + static JSON on GitHub Pages, no backend to pay for

## 🔌 Use the data (free JSON API)

The data files are plain static JSON you can consume from any app:

| Endpoint | Contents |
|---|---|
| [`/agenda.json`](https://zaysauro.github.io/agenda-cultural-api/agenda.json) | `updatedAt`, `count`, `sources`, `items`, `events` |
| [`/cinema.json`](https://zaysauro.github.io/agenda-cultural-api/cinema.json) | Movies currently showing |
| [`/data/events.json`](https://zaysauro.github.io/agenda-cultural-api/data/events.json) | Event list |

```js
const res = await fetch("https://zaysauro.github.io/agenda-cultural-api/agenda.json");
const { updatedAt, events } = await res.json();
```

## ⚙️ How it works

```
official sources ──► scraper/scrape.py ─────────┐
cinema sites     ──► scraper/update_cinema.py ──┼──► docs/*.json ──► GitHub Pages (site + API)
                      (GitHub Actions cron)      ┘
```

- **Sources:** Fundação Cultural de Curitiba, the City of Curitiba's events guide and news, Festival Primavera, ticketing listings and local cinemas
- **Schedule:** the agenda workflow runs at 09:00 and 21:00 UTC daily; cinema listings refresh every 30 minutes
- **Front end:** vanilla HTML/CSS/JS in `docs/` reading the JSON files

## 🚀 Run locally

```bash
pip install -r requirements.txt
python scraper/scrape.py          # refresh agenda data
python scraper/update_cinema.py   # refresh cinema listings
cd docs && python -m http.server 8000
```

Open http://localhost:8000.

## 🤝 Contributing

Know a venue or cultural source in Curitiba that's missing? Open an [issue](https://github.com/zaysauro/agenda-cultural-api/issues) with the URL, or add it to `SOURCES` in `scraper/scrape.py` and send a PR.

Want this for **your** city? Fork it, swap the sources, enable GitHub Pages, and you're live.

<div align="center">

**Lives in Curitiba or loves open civic data? ⭐ Star the project and share it.**

<sub>Event information belongs to the original publishers. Always check the official source before you go.</sub>

</div>
