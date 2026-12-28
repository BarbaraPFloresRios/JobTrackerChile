[![Scrape Jobs](https://github.com/BarbaraPFloresRios/JobTrackerChile/actions/workflows/scrape_jobs.yml/badge.svg)](https://github.com/BarbaraPFloresRios/JobTrackerChile/actions/workflows/scrape_jobs.yml)

# Chile JobTracker

# Latest Jobs

_Updated automatically from `data/recent_jobs.csv`._

| Title | Company | Location | Similarity | First Seen |
|---|---|---|---:|---|
| [Senior Product Owner](https://falabella.airavirtual.com/offer/635030/detail) | Falabella Retail | Las Condes, Metropolitana, Chile | 0.5069 | 2026-12-23 |
| [Especialista Sr Acquisition](https://postulawalmartchile.cl/vacantes/4594558) | Walmart Chile | Huechuraba, Metropolitana | 0.5021 | 2026-12-23 |
| [Junior Brand Manager - Data Analytics &amp; Insights](https://www.beiersdorf.com/career/jobs/638c31d258e10c58ee4c05b161ea25ea) | Beiersdorf S.A. | Santiago de Chile | 0.4995 | 2026-12-22 |
| [Product Owner](https://falabella.airavirtual.com/offer/635016/detail) | Falabella Retail | Las Condes, Metropolitana, Chile | 0.4959 | 2026-12-22 |
| [Project Manager Seller Performance](https://falabella.airavirtual.com/offer/635627/detail) | Falabella Retail | Las Condes, Metropolitana, Chile | 0.4870 | 2026-12-24 |
| [Analistas de Contract Management & Market Intelligence](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15766?c=cencosud) | cencosud | Santiago, REGION METROPOLITANA, CL | 0.4708 | 2026-12-22 |
| [Product Manager - Licores](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15777?c=cencosud) | cencosud | Santiago, REGION METROPOLITANA, CL | 0.4683 | 2026-12-23 |
| [Lider Partnerships](https://postulawalmartchile.cl/vacantes/4594521) | Walmart Chile | Huechuraba, Metropolitana | 0.4664 | 2026-12-23 |
| [Ingeniero Continuidad Operacional Senior](https://postulawalmartchile.cl/vacantes/4594803) | Walmart Chile | Huechuraba, Metropolitana | 0.4620 | 2026-12-24 |
| [Procurement Engagement Analyst Sr](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15764?c=cencosud) | cencosud | Santiago, REGION METROPOLITANA, CL | 0.4475 | 2026-12-22 |
| [Project Manager Revenue Management](https://falabella.airavirtual.com/offer/635176/detail) | Falabella Retail | Las Condes, Metropolitana, Chile | 0.4352 | 2026-12-24 |
| [Product Manager Reclamos y Solicitudes](https://falabella.airavirtual.com/offer/635281/detail) | Banco Falabella | Las Condes, Metropolitana, Chile | 0.4324 | 2026-12-24 |
| [Paid Media Senior](https://falabella.airavirtual.com/offer/635021/detail) | Seguros Falabella | Las Condes, Metropolitana, Chile | 0.4262 | 2026-12-23 |
| [Category Manager](https://falabella.airavirtual.com/offer/635376/detail) | Falabella Retail | Las Condes, Metropolitana, Chile | 0.4103 | 2026-12-24 |
| [Technical Lead](https://falabella.airavirtual.com/offer/635297/detail) | Falabella Corporativo | Santiago, Metropolitana, Chile | 0.4077 | 2026-12-24 |
| [Product Manager Jr Easy -Ferreteria](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15761?c=cencosud) | cencosud | Santiago, REGION METROPOLITANA, CL | 0.4046 | 2026-12-22 |
| [Product Manager Marketing Belleza](https://ripley.csod.com/ux/ats/careersite/4/home/requisition/36438?c=ripley) | Ripley | nan | 0.4044 | 2026-12-23 |
| [Ejecutivo/a Comercial, PT 20 hrs, Mall Plaza Vespucio](https://falabella.airavirtual.com/offer/635163/detail) | Seguros Falabella | La Florida, Metropolitana, Chile | 0.3967 | 2026-12-22 |
| [Senior Software Engineer](https://falabella.airavirtual.com/offer/635472/detail) | Falabella Corporativo | Las Condes, Metropolitana, Chile | 0.3958 | 2026-12-22 |
| [Jefe/a de Alianzas](https://falabella.airavirtual.com/offer/635278/detail) | Banco Falabella | Las Condes, Metropolitana, Chile | 0.3909 | 2026-12-24 |
| [Supervisor/a de Seguridad Transporte - Turno Tarde/Noche](https://salcobrand.trabajando.cl/trabajo-empleo/supervisor-a-de-seguridad-transporte-turno-tarde-noche/trabajo/6164684) | Empresas SB | Santiago, Metropolitana de Santiago | 0.3871 | 2026-12-23 |
| [Ejecutivo soporte semisenior](https://pf.trabajando.cl/trabajo-empleo/ejecutivo-soporte-semisenior/trabajo/6164445) | PF Alimentos | Talca, Maule | 0.3846 | 2026-12-23 |
| [Data Team Lead](https://falabella.airavirtual.com/offer/635180/detail) | Falabella Corporativo | Las Condes, Metropolitana, Chile | 0.3816 | 2026-12-22 |
| [Technical Lead Senior](https://bci.trabajando.cl/trabajo-empleo/technical-lead-senior/trabajo/6165144) | Banco Crédito e Inversiones | Las Condes, Metropolitana de Santiago | 0.3740 | 2026-12-24 |
| [Senior Incident IT Specialist](https://falabella.airavirtual.com/offer/635028/detail) | Falabella Corporativo | Santiago, Metropolitana, Chile | 0.3736 | 2026-12-22 |

# About

A lightweight job monitoring and semantic matching system built in Python.

JobTracker automatically collects openings directly from company career pages, maintains historical records of job postings, and ranks opportunities using semantic similarity against a configurable candidate profile.

## Current Features

* Scrape job postings directly from company career pages
* Support multiple companies
* Detect newly discovered openings
* Track historical job data over time
* Run automatically using GitHub Actions
* Store structured datasets as CSV files
* Export recent jobs from the last 7 days
* Semantic job matching using sentence embeddings
* Configurable candidate profile for personalized ranking
* Cosine similarity scoring between jobs and candidate profile

## Status

Active personal project focused on job discovery, semantic search, and recommendation workflows.
