# Hi, I'm Krzysztof 👋

**Data Engineering · DevOps · Test Automation**

Automation and Robotics student at AGH University of Science and Technology. I build things that run unattended and tell you when they break: data pipelines with quality checks, CI/CD workflows, and automated tests.

- 🧪 **Now:** writing UI and API test automation in **Playwright + TypeScript** at work
- 🔧 **Building:** an hourly ETL pipeline on GitHub Actions + PostgreSQL that scores weather forecasts against reality ([live dashboard](https://krzwit.github.io/Open-Meteo-API/))
- 🎯 **Looking for:** junior / internship roles in Data Engineering, DevOps or QA Automation

## Featured projects

### 🌦️ [Weather Pipeline: Open-Meteo → PostgreSQL → live dashboard](https://github.com/KrzWit/Open-Meteo-API)
An ETL pipeline that runs every hour on GitHub Actions, loads data for several European cities into PostgreSQL (Neon) and publishes a dashboard answering one question: *how far ahead can you trust a weather forecast?*
- Layered storage (raw JSONB → curated → immutable forecast snapshots) and idempotent upserts
- Data quality checks before every load, retries with backoff, and a run log shown on the dashboard
- Unit tests and integration tests against a real PostgreSQL in CI

`Python` `PostgreSQL` `SQL` `Docker` `GitHub Actions` `pytest` · **[▶ Live dashboard](https://krzwit.github.io/Open-Meteo-API/)**

### 🎭 [Playwright E2E Framework](https://github.com/KrzWit/playwright-e2e-framework)
A UI + API test automation framework in strict TypeScript: page objects through fixtures, Zod contract checks on API responses, generated test data, accessibility scans, and cross-browser runs. CI runs the tests in 4 shards and publishes the merged HTML report.

`TypeScript` `Playwright` `Zod` `axe-core` `GitHub Actions` · **[▶ Test report](https://krzwit.github.io/playwright-e2e-framework/)**

### 📝 [Flask Notes API](https://github.com/KrzWit/flask-notes-api)
A REST API with CRUD, search, sorting, pagination and a health check, packaged with Docker.

`Python` `Flask` `REST` `Docker`

### 🏭 [Smart Factory Automation](https://github.com/KrzWit/SMART-FACTORY-AUTOMATION-SYSTEM-DESIGNED-IN-CISCO-PACKET-TRACER)
An industrial IoT network simulated in Cisco Packet Tracer: RFID access control, conveyors, sensors, energy storage and fire protection, managed from a central control panel.

`IoT` `Networking` `Cisco Packet Tracer`

## Tech stack

**Data:**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)

**DevOps & cloud:**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**Testing & automation:**
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)

**Backend:**
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-005571?style=flat)

## What I care about

- **Idempotent, observable pipelines.** A rerun never duplicates data, and a failed run is visible right away.
- **Tests that earn their place.** Fast API checks for the business rules, a few stable E2E journeys, and no fixed `sleep`s.
- **Automation over checklists.** If I do something twice, it goes into a script or a workflow.

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Krzysztof_Witek-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/krzysztof-witek-b4320b315/)

### 🐍 Contribution Snake

![snake svg](https://raw.githubusercontent.com/KrzWit/KrzWit/output/github-snake.svg#gh-light-mode-only)
![snake svg](https://raw.githubusercontent.com/KrzWit/KrzWit/output/github-snake-dark.svg#gh-dark-mode-only)
