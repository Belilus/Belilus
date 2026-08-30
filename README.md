# Asaf Belilus

**M.Sc. student** · software & computer vision · building data-heavy platforms for competitive swimming

Tel Aviv, Israel · [LinkedIn](https://www.linkedin.com/in/asaf-belilus) · [Email](mailto:asafb1998@gmail.com)

---

## What I build

### SwimEdge — federation swim platform *(private development)*

Solo full-stack product for Israeli swimming federations and clubs: public discovery portal, live meet operations, searchable performance archive, roster control, rankings, and national-team tooling.

**Problem it solves:** federations still run championships on PDFs and fragmented club tools — results arrive days late, Hebrew names splinter across sources, and swimmers have no single career view.

**How I approached it:** geometry-based PDF ingestion, domain-driven backend (Java / Spring), React UI with Hebrew / English / Russian, thousands of automated tests, and a phased ship path from archive absorption to live meet lifecycle.

Source is private while the product matures. Public companion: **[SwimData-IL](https://github.com/Belilus/swimdata-il)** (same data-management ideas at course scale).

---

### SwimData-IL — BGU Data Management (Spring 2026)

**ISA competition PDFs → normalised relational database** with real entity resolution, BCNF schema, analytical SQL, and an interactive dashboard.

| | Detail |
|---|---|
| **Scale** | 4,770 swims · 1,311 swimmers · 72 club spellings → 39 canonical clubs |
| **Headline** | Bilingual entity resolution + 98.3% deterministic bridge across Hebrew start lists and English results |
| **Try it** | [Live showcase](https://belilus.github.io/swimdata-il/) · [Repo](https://github.com/Belilus/swimdata-il) · [2-min demo guide](https://github.com/Belilus/swimdata-il/blob/main/DEMO.md) |

```bash
git clone https://github.com/Belilus/swimdata-il && cd swimdata-il
python3 -m pip install -r requirements.txt && bash build.sh
# → open web/dashboard.html locally (full interactive build; not committed — swimmer privacy)
```

---

### M.Sc. research — underwater kinematics *(private repo)*

Computer vision pipeline for **3D joint-angle reconstruction** from monocular underwater video: forward/inverse kinematics, physics-based simulation (SWUM), staged error budgets, and golden-file regression across 43 annotated frames.

**Setting:** Ben-Gurion University · biomechanics / motion analysis adjacent to robotics motion pipelines.

Code and raw lab data stay private; methodology aligns with published underwater motion-analysis practice.

---

## Public repositories

| Project | Focus |
|---------|--------|
| [**swimdata-il**](https://github.com/Belilus/swimdata-il) | Data engineering · PDF ETL · PostgreSQL · entity resolution |
| [**xv6-riscv**](https://github.com/Belilus/xv6-riscv) | Operating systems · RISC-V · xv6 |
| [**Medical_Warehouse**](https://github.com/Belilus/Medical_Warehouse) | Data warehouse · SQL analytics |
| [**Client-Server**](https://github.com/Belilus/Client-Server) | Networked systems coursework |
| [**Set_Card_Game**](https://github.com/Belilus/Set_Card_Game) | Java · game logic |

---

## Contact

Open to software engineering, data engineering, computer vision / robotics-adjacent research, and product engineering roles.

**Resume:** shared on application — [email me](mailto:asafb1998@gmail.com) for the version that fits your team.
