<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img alt="Júnior Fernando Stahl" src="assets/header-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/juniorstahl/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:juniorstahl@gmail.com">juniorstahl@gmail.com</a> &nbsp;·&nbsp;
  <a href="https://github.com/junioorst?tab=repositories">Repositories</a>
</p>

<p align="center">
  <sub><a href="#about">About</a> &nbsp;|&nbsp; <a href="#selected-work">Selected work</a> &nbsp;|&nbsp; <a href="#stack">Stack</a> &nbsp;|&nbsp; <a href="#education">Education</a> &nbsp;|&nbsp; <a href="#recognition">Recognition</a></sub>
</p>

<br>

## About

I'm a Software Engineering student at PUCRS and an R&D intern at the Laboratory of Innovation in Software (LIS), a partnership between PUCRS and HP. I work on a computer vision research and development project, building Python solutions for video processing and analysis. I develop modular, reusable components for data pipelines, from reading the files to visualizing the results, using OpenCV, NumPy and pandas. My work has covered 3D geometry and camera calibration, streaming of multiple videos and a plugin architecture that lets new visualizations be added without changing the core of the system. I also took part in migrating the project to a new workflow platform and optimized a rendering step, cutting its runtime from about 13 to under 3 minutes. Day to day, I use Git, code review and automated tests with pytest.

Before that, I spent almost three years as a forensic document analyst, examining IDs and passports for fraud, investigating deepfake-related patterns through liveness detection and reviewing the cases where AI-automated verification got it wrong. That work taught me to look at data from the failure side: where inputs break assumptions, where edge cases hide and why validation matters as much as the model.

Now I'm moving toward Data Engineering, building pipelines with Airflow, dbt and PostgreSQL in personal projects. I'm open to Data Engineering, Software Engineering and Data Analytics roles.

## Selected work

### [Traffic Accidents POA](https://github.com/junioorst/traffic-accidents-poa)

A monthly data pipeline built on public traffic accident records from Porto Alegre, covering 87,000+ accidents and 37,000+ victims.

- An Airflow DAG waits for the city's open data portal to publish new data, then loads it into PostgreSQL
- dbt rebuilds the models that feed a Metabase dashboard
- 14 dbt data tests and Pytest unit tests protect data quality
- Everything runs locally with Docker Compose

`Python` · `Airflow` · `PostgreSQL` · `dbt` · `Metabase` · `Docker`

### [Weather ETL](https://github.com/junioorst/weather-etl)

A modular ETL that pulls weather data from a public API, cleans it with Pandas and stores hourly records in SQLite.

- Code split into separate extract, transform and load modules
- Focus on clear structure and reusable, testable steps

`Python` · `Pandas` · `SQLite`

### [Pulso](https://github.com/nicolaszk/Pulso)

Team project that won 1st place at the 9th PUCRS Software Engineering Hackathon (Fin-X challenge).

- Re-prioritizes the SUS surgery queue as new clinical data arrives
- Explains each change in plain language, so the decision stays understandable
- The regulating physician always has the final say

`Team project` · `Open source`

---

## Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,java,spring,c,docker,postgres,mysql,mongodb,aws,git,linux&theme=dark" />
</p>

**Languages** &nbsp; Python · Java · C · SQL<br>
**Backend** &nbsp; FastAPI · Spring Boot · REST APIs<br>
**Data** &nbsp; Airflow · dbt · Pandas · NumPy · Metabase · Data modeling · Data warehousing<br>
**Computer vision** &nbsp; OpenCV<br>
**Cloud** &nbsp; AWS (S3, Athena, Lambda)<br>
**Databases** &nbsp; PostgreSQL · MySQL · Oracle · MongoDB · SQLite<br>
**Practices** &nbsp; Git · Linux · Pytest · Docker Compose · Code review · Agile/Scrum

---

## Education

**BSc in Software Engineering**, PUCRS &nbsp;·&nbsp; 2024 to 2028 (expected)<br>
**Technical high school diploma in Computer Science**, IFSUL &nbsp;·&nbsp; 2017 to 2020

## Recognition

🥇 &nbsp;1st place, 9th PUCRS Software Engineering Hackathon (Fin-X challenge)<br>
🥇 &nbsp;1st place, DiveIn Challenge 2026<br>
🎖️ &nbsp;Academic merit, PUCRS 2024/2 and 2025/1<br>
📄 &nbsp;Published research on teaching basic computing through gamification

## Certifications and languages

Associate Data Engineer in SQL and Database Design (DataCamp) &nbsp;·&nbsp; EF SET C2 &nbsp;·&nbsp; Goethe-Zertifikat A1<br>
Portuguese (native) &nbsp;·&nbsp; English (fluent) &nbsp;·&nbsp; French (basic) &nbsp;·&nbsp; German (basic)

<br>

<details>
<summary>Fun fact</summary>

I spent almost three years analysing images of passports and driver's licenses, and I still can't look at an ID without hunting for something off.

</details>
