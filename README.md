# Alexis Aquino Miranda

**Junior Java Backend Developer · IT Support · Data Integration**

📍 Geneva, Switzerland · EU citizen, Swiss B permit · Open to junior developer, application support, IT support and data roles in Geneva and Lausanne

[Portfolio & CV (FR/EN)](https://alexis-portfolio-lovat.vercel.app) · [LinkedIn](https://www.linkedin.com/in/alexis-aquino-miranda-053b0a252) · [Email](mailto:alexaquinomiranda@gmail.com)

---

I'm a junior developer with a Higher Technician Diploma in Cross-Platform Application Development (DAM). I build backend applications with **Java 21 and Spring Boot**, and I'm especially interested in data flows: import, validation, traceability and distribution.

My main project, **FlowForge ETL**, is a file-processing platform inspired by the data-management tools used in banking. I also bring **IT support** experience (incident diagnosis, ticketing, documentation, Agile/Scrum) and self-directed practice with **Markit EDM and SQL** on financial data.

I use AI coding assistants as a productivity tool, and I review and test everything that goes into my code.

## ⭐ Featured project: [FlowForge ETL](https://github.com/Alexis-miranda/flowforge-etl)

**The problem:** in finance, data files arrive every day. They must be validated, traced and protected against duplicates before they reach downstream systems.

**What FlowForge does:**

- Imports CSV files through a secured REST API (Spring Security, ADMIN/VIEWER roles, BCrypt)
- Validates every row, keeps rejection reasons and persists data in PostgreSQL (Flyway migrations)
- Processes requests asynchronously and reliably: PostgreSQL outbox → RabbitMQ → worker, with retries and a dead-letter queue
- Blocks duplicate loads with SHA-256 hashing and generates FRONT output files
- 9 Maven modules, React/TypeScript dashboard, Docker Compose, GitHub Actions, JUnit 5 and Mockito tests

```
React dashboard → REST API (Spring Boot) → PostgreSQL + outbox → RabbitMQ → Worker → Cash pipeline → PostgreSQL + FRONT file
```

📖 [Full case study on my portfolio](https://alexis-portfolio-lovat.vercel.app/projects/flowforge-etl)

### Other project

**[Football Championship Microservices](https://github.com/Alexis-miranda/collectionPlayers)**: Spring Boot services for players, teams and statistics, with REST, OpenFeign, Spring Data JPA, PostgreSQL and MySQL.

## 🛠️ Tech stack

| Area | Tools |
| --- | --- |
| Backend | Java 21, Spring Boot, Spring Security, REST APIs, Maven |
| Data | SQL, PostgreSQL, SQL Server, MySQL, Flyway, ETL, Markit EDM, Python (data analysis) |
| Integration | RabbitMQ, Transactional Outbox, CSV/XML, SFTP |
| Quality & DevOps | JUnit 5, Mockito, Docker, Docker Compose, GitHub Actions, Git, Linux |
| Support & tools | Incident management, ticketing, Jira, Confluence, SharePoint, Agile/Scrum |
| Basics | React, TypeScript, AWS, Azure, Kubernetes, OpenShift |

## 💼 Experience

- **Cleaning and Maintenance Agent**, JL Service SA, Geneva · May 2026 – present
- **Landscaper**, Uni'Vert SA, Gruyère (FR) · Sep 2025 – Dec 2025
- **Agricultural Worker**, Gapany farm, Écharlens (FR) · Mar 2024 – Aug 2025
- **IT Support Intern**, Fractalia Remote Systems, Spain · Jan 2023 – Jun 2023: user support, incident resolution, ticketing and documentation (Jira, Confluence, SharePoint) in an Agile/Scrum team
- **Self-directed practice: Markit EDM and SQL** · 2023: loading, validating and distributing financial data (CSV, XML, Excel via SFTP), SQL queries, Front Office / Back Office data flows. Learning access, outside any employment contract.

## 🎓 Education & certificates

- **Higher Technician Diploma in Cross-Platform Application Development (DAM)**, IES Barajas, Madrid · 2021 – 2023
- Google Technical Support Fundamentals · Red Hat Linux Fundamentals · IBM Introduction to Containers (Docker, Kubernetes, OpenShift)
- Google Data Analytics Professional Certificate (in progress)

## 🌍 Languages

Spanish (native) · French (B1+, used daily) · English (A2, intensive course in progress)
