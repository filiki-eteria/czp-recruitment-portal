# CZP // Recruitment Portal

**The system is broken. You weren't invited here by accident.**

The official recruitment portal for **Core Zion Protocol (CZP)** - a fictional hacktivist organization from *Steal This Game*, a first-person stealth-hacking game in development by **Filiki Eteria Games**.

This website is designed as an extension of the game's universe: part recruitment interface, part development showcase.

**[ENTER THE RECRUITMENT PORTAL](https://filiki-eteria.github.io/czp-recruitment-portal/)**

---

## About Steal This Game

*Steal This Game* is a single-player, first-person stealth-hacking experience built around observation, infiltration, and player-driven problem-solving.

CZP invites prospective operators to take part in a recruitment simulation. Observe patrols, scan devices and decide how to reach the target terminal. If a guard catches you, be ready to stand your ground with your katana.

**Development stage** - Core gameplay prototyping.

Device connections, suspicion and coordinated security responses are playable in the internal prototype. Digital Duels are in design.

## The Recruitment Portal

The field manual introduces the simulation. Four design records distinguish prototypes from planned encounters. The roadmap covers the public demo (01–05) and full game (06–10). Campaign site identities remain classified while the locations are under consideration.

The archive carries short CZP transmissions for major milestones. Detailed development posts belong on the studio’s social channels.

## Technology

| Component | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 |
| Interactivity | Vanilla JavaScript |
| Content management | JSON |
| Hosting | GitHub Pages |

No frontend frameworks, build pipelines, or backend services are required.

Content is separated from presentation, allowing development updates without modifying the page structure.

## Project Structure

```text
czp-recruitment-portal/
├── index.html
├── styles.css
├── script.js
├── data/
│   └── content.json
└── assets/
    ├── czp-emblem.png
    └── favicon.png
```

## Development Updates

The portal is maintained alongside the development of *Steal This Game*.

The public content file, `data/content.json`, controls:

- Design case statuses: `DESIGNED`, `PROTOTYPED`, `IMPLEMENTED`.
- Gameplay demonstrations, displayed only when enabled and available.
- Development milestones and their completion states.
- Clearance status for three campaign sites.
- Short recruitment transmissions.
- Links to the project repository and future playable demo.

The portal is intended to evolve with the game rather than present unfinished features as completed work.

## Running Locally

Clone the repository:

```bash
git clone https://github.com/filiki-eteria/czp-recruitment-portal.git
cd czp-recruitment-portal
```

Start a local server:

```bash
python -m http.server 8000
```

Open `http://localhost:8000` in your browser.

A local server is recommended because the website loads its content from `data/content.json` using the Fetch API.

## About the Developer

**Filiki Eteria Games** is the independent developer identity behind *Steal This Game*.

The project brings together interests in software engineering, cybersecurity, interactive systems, and game design.

The goal is to build a stealth-hacking experience where understanding the environment matters more than following a predefined solution.

---

**Steal This Game** - In Development  
**Core Zion Protocol** - Fictional Hacktivist Organization  
**Filiki Eteria Games** - Independent Game Development Studio

*Infiltrate. Exploit. Subvert. Question.*
