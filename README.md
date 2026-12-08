<h1 align="center">Hi, I'm Miracle Fasola 👋</h1>
<h3 align="center">Backend Engineer · Fintech & HealthTech · Python / Django / Distributed Systems</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/fasolamiracle"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://medium.com/@mimidev"><img src="https://img.shields.io/badge/Medium-1A8917?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"></a>
  <a href="https://mimecore.com"><img src="https://img.shields.io/badge/MimeCore_Health-0F766E?style=for-the-badge&logoColor=white" alt="MimeCore Health"></a>
</p>

---

## 👨‍💻 About Me

I'm a backend engineer focused on system design: multi-tenant architectures, service-based systems and reliable background processing. I work mostly in **Python/Django**, ship in **Docker**, and run what I build in production.

- 🏦 **Day job:** Software Engineer at **United Bank for Africa (UBA)**
- 🏥 **Building:** [**MimeCore Health**](https://mimecore.com), a hospital system where patient records move between hospitals with the patient's consent. Now onboarding its first hospitals.
- 🌱 **Exploring:** healthcare interoperability, HMO claims integrations, system design at scale

---

## 🚀 What I'm Working On

### 🏥 MimeCore Health · Founder & Lead Engineer
**Stack:** `Django` `DRF` `PostgreSQL (schema-per-tenant)` `Celery` `Redis` `JWT/RS256` `OAuth 2.0` `Docker` `Nginx` `AWS S3/SES`

A multi-tenant hospital management platform that gives every patient in Nigeria **one identity across hospitals**.
- **Consent-based record sharing:** with the patient's consent, a doctor sees their allergies, diagnoses and results from other hospitals. Every entry shows which hospital recorded it, and every access is logged.
- **Identity kept apart from clinical data:** a standalone identity provider issues RS256-signed JWTs, and the hospital service verifies them with only the public key, so a compromised hospital service can't create credentials.
- **Schema-per-tenant isolation** using django-tenants. One patient record covers a whole hospital group, and each branch's clinical chart is assembled when it's read.
- **Security:** hardened OAuth (nonce binding, single-use tokens), two-step sign-in, break-glass access with notifications, and an append-only audit trail.
- **A full hospital system:** patient portal, ICD-10 diagnoses, pharmacy and inventory with expiry alerts, billing and HMO claims tracking, follow-up and medication reminders, and offline sync.
- **Self-hosted:** Docker Compose behind Nginx on my own servers.
- **In progress: HMO claims automation.** Hospitals submit ICD-10-coded, itemised claims to HMOs straight from MimeCore, then track pre-authorisation and settlement there, with no paperwork and no chasing.

### 🏦 Software Engineer · United Bank for Africa (UBA)
- Co-developing an automated reconciliation and settlement system that **replaces a manual process end to end**.
- Building integrations that connect partner solutions to the bank's platforms.

---

## 🗂️ Past Projects

### ⚽ WosoAPI · Women's Football Statistics Platform *(Jan 2025 – Mar 2026)*
**Stack:** `Django REST Framework` `PostgreSQL` `AWS` `JWT`

- The first **free statistics API just for women's football**, covering Europe's top 5 leagues and the NWSL for hundreds of users a month.
- AWS infrastructure (EC2, CloudWatch, SNS, VPC) running at **$0/month**, with custom metrics and alerts.
- FBref scraping pipeline, JWT authentication with email verification, and scheduled cleanup jobs. **80,000+ impressions on X** at launch.
- [Code](https://github.com/MiracleFasola/WosoAPI)

---

## 🛠️ Tech Stack

**Languages:** Python · SQL<br>
**Backend:** Django · Django REST Framework · Celery · REST API design · Multi-tenant architecture · JWT / OAuth 2.0<br>
**Data:** PostgreSQL · Oracle · MySQL · Redis · RabbitMQ<br>
**Infra & DevOps:** Docker · Docker Compose · Nginx · Linux · Git & GitHub<br>
**Cloud:** AWS (EC2, S3, SES, RDS, Lambda, API Gateway, CloudWatch, SNS, VPC, IAM, CloudFormation)<br>
**Observability:** Grafana · Prometheus · CloudWatch

---

## 🎓 Certifications & Education

- 🏅 AWS Certified Solutions Architect – Associate
- 🏅 AWS Certified Cloud Practitioner
- 🏅 ALX Africa Software Engineering
- 🎓 BSc (Hons) Biological Sciences, Federal University of Agriculture, Abeokuta (2:1)

---

## 📫 Connect

<p align="center">
  <a href="https://www.linkedin.com/in/fasolamiracle"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://x.com/d__apexpredator"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"></a>
  <a href="https://medium.com/@mimidev"><img src="https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"></a>
  <a href="mailto:fasolamiracle001@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://mimecore.com"><img src="https://img.shields.io/badge/MimeCore_Health-0F766E?style=for-the-badge&logoColor=white" alt="MimeCore Health"></a>
</p>
