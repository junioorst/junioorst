<h1 align="center">Hey there, I'm Júnior Stahl</h1>

<p align="center">
  <i>Software Engineering student building data pipelines and backend services</i>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/juniorstahl/"><img src="https://img.shields.io/badge/LinkedIn-0A98B4?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:juniorstahl@gmail.com"><img src="https://img.shields.io/badge/E--mail-0A98B4?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

```python
from dataclasses import dataclass, field

@dataclass
class JuniorStahl:
    studying: str = "Software Engineering @ PUCRS"
    working: str = "R&D intern @ Laboratory of Innovation in Software (LIS)"
    location: str = "Porto Alegre, Brazil"
    languages: list = field(default_factory=lambda: ["Python", "SQL", "Java"])
    learning: list = field(default_factory=lambda: ["Data Engineering", "AWS"])
    open_to: list = field(default_factory=lambda: [
        "Data Engineering", "Software Engineering", "Data Analytics"])

    def how_i_build(self):
        return "extract >> transform >> load"
```

---

## 🧭 Path

- **Now:** R&D intern at the Laboratory of Innovation in Software (LIS), a PUCRS and HP partnership, working on computer vision pipelines and backend services
- **Before:** almost three years in forensic analysis of identity documents, reviewing where AI verification systems got it wrong

---

## 🧰 Skills

| I use | I'm learning | Next |
| --- | --- | --- |
| Python, SQL, Java | AWS (S3, Athena, Lambda) | Spark |
| PostgreSQL, MySQL, SQLite | Data modeling | Terraform |
| Airflow, dbt, Pandas | Cloud architecture | Streaming |
| FastAPI, Docker, Pytest | | |

<div align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,java,spring,c,docker&theme=dark" /><br>
  <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,aws,git,linux&theme=dark" />
</div>

---

## 📂 Projects

| Project | What it is | Stack |
| --- | --- | --- |
| [Traffic Accidents POA](https://github.com/junioorst/traffic-accidents-poa) | Monthly Airflow pipeline on 87,000+ accidents and 37,000+ victims, with 14 dbt data tests and a Metabase dashboard | `Python` `PostgreSQL` `dbt` `Airflow` `Docker` |
| [Weather ETL](https://github.com/junioorst/weather-etl) | Modular ETL that pulls weather data from an API, cleans it with Pandas and stores it in SQLite | `Python` `Pandas` `SQLite` |
| [Pulso](https://github.com/nicolaszk/Pulso) | 🥇 1st place at the 9th PUCRS Software Engineering Hackathon (Fin-X challenge). Re-prioritizes the SUS surgery queue as new clinical data arrives, with plain language explanations | Team project, open source |

---

## 🎓 Education

- BSc in Software Engineering, PUCRS (2024 to 2028, expected)
- Technical degree in Information Technology, IFSUL (2017 to 2021)

---

## 🏅 Recognition

- 🥇 1st place, 9th PUCRS Software Engineering Hackathon (Fin-X challenge)
- 🥇 1st place, DiveIn Challenge 2026
- 🎖️ Academic merit, PUCRS 2024/2 and 2025/1
- 📄 Published research on teaching basic computing through gamification

---

## 📜 Certifications and languages

- Associate Data Engineer in SQL and Database Design (DataCamp)
- EF SET C2 and Goethe-Zertifikat A1
- 🗣️ Portuguese (native), English (fluent), French (basic), German (basic)

<details>
<summary>🔎 Fun fact</summary>

I spent almost three years analysing images of passports and driver's licenses, and I still can't look at an ID without hunting for something off.

</details>
