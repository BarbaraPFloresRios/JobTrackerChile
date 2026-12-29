[![Scrape Jobs](https://github.com/BarbaraPFloresRios/JobTrackerChile/actions/workflows/scrape_jobs.yml/badge.svg)](https://github.com/BarbaraPFloresRios/JobTrackerChile/actions/workflows/scrape_jobs.yml)

# Chile JobTracker

# Latest Jobs

_Updated automatically from `data/recent_jobs.csv`._

| Title | Company | Location | Similarity | First Seen |
|---|---|---|---:|---|
| [Senior Product Owner](https://falabella.airavirtual.com/offer/635030/detail) | Falabella Retail | Las Condes, Metropolitana, Chile | 0.5069 | 2026-12-23 |
| [Especialista Sr Acquisition](https://postulawalmartchile.cl/vacantes/4594558) | Walmart Chile | Huechuraba, Metropolitana | 0.5021 | 2026-12-23 |
| [Product Manager Frutas & Verduras 🛒💚](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15801?c=cencosud) | cencosud | Santiago, REGION METROPOLITANA, CL | 0.4920 | 2026-12-28 |
| [Project Manager Seller Performance](https://falabella.airavirtual.com/offer/635627/detail) | Falabella Retail | Las Condes, Metropolitana, Chile | 0.4870 | 2026-12-24 |
| [Product Manager - Licores](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15777?c=cencosud) | cencosud | Santiago, REGION METROPOLITANA, CL | 0.4683 | 2026-12-23 |
| [Lider Partnerships](https://postulawalmartchile.cl/vacantes/4594521) | Walmart Chile | Huechuraba, Metropolitana | 0.4664 | 2026-12-23 |
| [Ingeniero Continuidad Operacional Senior](https://postulawalmartchile.cl/vacantes/4594803) | Walmart Chile | Huechuraba, Metropolitana | 0.4620 | 2026-12-24 |
| [Asistente de Visual, FT 42 Hrs, Falabella Puerto Montt](https://falabella.airavirtual.com/offer/635489/detail) | Falabella Retail | Puerto Montt, Los Lagos, Chile | 0.4603 | 2026-12-29 |
| [Senior Delivery Consultant - Security, ProServe, Global ProServe Security LATAM](https://www.amazon.jobs/en/jobs/10637835/senior-delivery-consultant-security-proserve-global-proserve-security-latam) | amazon | CL, RM, Comuna De Providencia | 0.4477 | 2026-12-28 |
| [Project Manager Revenue Management](https://falabella.airavirtual.com/offer/635176/detail) | Falabella Retail | Las Condes, Metropolitana, Chile | 0.4352 | 2026-12-24 |
| [Product Manager Reclamos y Solicitudes](https://falabella.airavirtual.com/offer/635281/detail) | Banco Falabella | Las Condes, Metropolitana, Chile | 0.4324 | 2026-12-24 |
| [Paid Media Senior](https://falabella.airavirtual.com/offer/635021/detail) | Seguros Falabella | Las Condes, Metropolitana, Chile | 0.4262 | 2026-12-23 |
| [Category Manager](https://falabella.airavirtual.com/offer/635376/detail) | Falabella Retail | Las Condes, Metropolitana, Chile | 0.4103 | 2026-12-24 |
| [Technical Lead](https://falabella.airavirtual.com/offer/635297/detail) | Falabella Corporativo | Santiago, Metropolitana, Chile | 0.4077 | 2026-12-24 |
| [Product Manager Marketing Belleza](https://ripley.csod.com/ux/ats/careersite/4/home/requisition/36438?c=ripley) | Ripley | nan | 0.4044 | 2026-12-23 |
| [Ejecutivo Banca Personas - Antofagasta ](https://bancodechile.trabajando.cl/trabajo-empleo/ejecutivo-banca-personas-antofagasta/trabajo/6165688) | Banco de Chile | Antofagasta, Antofagasta | 0.3972 | 2026-12-28 |
| [Supervisor/a de Cajas, FT 42Hrs, Falabella Antofagasta](https://falabella.airavirtual.com/offer/636104/detail) | Falabella Retail | Antofagasta, Antofagasta, Chile | 0.3959 | 2026-12-29 |
| [Back End Software Engeneer](https://falabella.airavirtual.com/offer/635685/detail) | Seguros Falabella | Las Condes, Metropolitana, Chile | 0.3917 | 2026-12-28 |
| [Jefe/a de Alianzas](https://falabella.airavirtual.com/offer/635278/detail) | Banco Falabella | Las Condes, Metropolitana, Chile | 0.3909 | 2026-12-24 |
| [Back End Software Engeneer](https://falabella.airavirtual.com/offer/635684/detail) | Seguros Falabella | Las Condes, Metropolitana, Chile | 0.3893 | 2026-12-28 |
| [Back End Software Engeneer](https://falabella.airavirtual.com/offer/635686/detail) | Seguros Falabella | Las Condes, Metropolitana, Chile | 0.3887 | 2026-12-28 |
| [Supervisor/a de Seguridad Transporte - Turno Tarde/Noche](https://salcobrand.trabajando.cl/trabajo-empleo/supervisor-a-de-seguridad-transporte-turno-tarde-noche/trabajo/6164684) | Empresas SB | Santiago, Metropolitana de Santiago | 0.3871 | 2026-12-23 |
| [Jefe de Ventas - Paris Arica](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15808?c=cencosud) | cencosud | Arica, REGIÓN DE ARICA Y PARINACOTA, CL | 0.3866 | 2026-12-29 |
| [Ejecutivo soporte semisenior](https://pf.trabajando.cl/trabajo-empleo/ejecutivo-soporte-semisenior/trabajo/6164445) | PF Alimentos | Talca, Maule | 0.3846 | 2026-12-23 |
| [Planogramador Beauty F](https://falabella.airavirtual.com/offer/634666/detail) | Falabella Retail | Santiago, Metropolitana, Chile | 0.3810 | 2026-12-28 |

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
