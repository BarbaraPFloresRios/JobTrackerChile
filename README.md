[![Scrape Jobs](https://github.com/BarbaraPFloresRios/JobTrackerChile/actions/workflows/scrape_jobs.yml/badge.svg)](https://github.com/BarbaraPFloresRios/JobTrackerChile/actions/workflows/scrape_jobs.yml)

# Chile JobTracker

# Latest Jobs

_Updated automatically from `data/recent_jobs.csv`._

| Title | Company | Location | Similarity | First Seen |
|---|---|---|---:|---|
| [Product Manager Ecommerce](https://falabella.airavirtual.com/offer/635478/detail) | Tottus | Santiago, Metropolitana, Chile | 0.5324 | 2026-12-29 |
| [Product Manager Frutas & Verduras 🛒💚](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15801?c=cencosud) | cencosud | Santiago, REGION METROPOLITANA, CL | 0.4920 | 2026-12-28 |
| [Project Manager Seller Performance](https://falabella.airavirtual.com/offer/635627/detail) | Falabella Retail | Las Condes, Metropolitana, Chile | 0.4870 | 2026-12-24 |
| [Ingeniero Continuidad Operacional Senior](https://postulawalmartchile.cl/vacantes/4594803) | Walmart Chile | Huechuraba, Metropolitana | 0.4620 | 2026-12-24 |
| [Asistente de Visual, FT 42 Hrs, Falabella Puerto Montt](https://falabella.airavirtual.com/offer/635489/detail) | Falabella Retail | Puerto Montt, Los Lagos, Chile | 0.4603 | 2026-12-29 |
| [Ejecutivo Comercial de Inmuebles  - Marketplace](https://mercadolibre.eightfold.ai/careers/job/46451001) | mercadolibre | Región Metropolitana de Santiago,Chile | 0.4555 | 2026-12-30 |
| [Senior Delivery Consultant - Security, ProServe, Global ProServe Security LATAM](https://www.amazon.jobs/en/jobs/10637835/senior-delivery-consultant-security-proserve-global-proserve-security-latam) | amazon | CL, RM, Comuna De Providencia | 0.4477 | 2026-12-28 |
| [Account Executive \| Zona Norte](https://jobs.smartrecruiters.com/DeliveryHero/744000169391093) | PedidosYa | Viña del Mar | 0.4418 | 2026-12-30 |
| [Project Manager Revenue Management](https://falabella.airavirtual.com/offer/635176/detail) | Falabella Retail | Las Condes, Metropolitana, Chile | 0.4352 | 2026-12-24 |
| [Brand Business Leader](https://careers.loreal.com/en/job/santiago/brand-business-leader/3456/48206366336) | L'Oréal | Santiago, Santiago Metropolitan | 0.4337 | 2026-12-30 |
| [Product Manager Reclamos y Solicitudes](https://falabella.airavirtual.com/offer/635281/detail) | Banco Falabella | Las Condes, Metropolitana, Chile | 0.4324 | 2026-12-24 |
| [Category Manager](https://falabella.airavirtual.com/offer/635376/detail) | Falabella Retail | Las Condes, Metropolitana, Chile | 0.4103 | 2026-12-24 |
| [Diseñador Gráfico - Huechuraba](https://pf.trabajando.cl/trabajo-empleo/disenador-grafico-huechuraba/trabajo/6166339) | PF Alimentos | Huechuraba, Metropolitana de Santiago | 0.4093 | 2026-12-29 |
| [Technical Lead](https://falabella.airavirtual.com/offer/635297/detail) | Falabella Corporativo | Santiago, Metropolitana, Chile | 0.4077 | 2026-12-24 |
| [Ejecutivo Banca Personas - Antofagasta ](https://bancodechile.trabajando.cl/trabajo-empleo/ejecutivo-banca-personas-antofagasta/trabajo/6165688) | Banco de Chile | Antofagasta, Antofagasta | 0.3972 | 2026-12-28 |
| [Data Analyst](https://falabella.airavirtual.com/offer/635924/detail) | Banco Falabella | Las Condes, Metropolitana, Chile | 0.3970 | 2026-12-29 |
| [Supervisor/a de Cajas, FT 42Hrs, Falabella Antofagasta](https://falabella.airavirtual.com/offer/636104/detail) | Falabella Retail | Antofagasta, Antofagasta, Chile | 0.3959 | 2026-12-29 |
| [Category Manager Vestuario](https://falabella.airavirtual.com/offer/635977/detail) | Tottus | Santiago, Metropolitana, Chile | 0.3950 | 2026-12-30 |
| [Analista Senior Compensaciones](https://falabella.airavirtual.com/offer/635485/detail) | Falabella Corporativo | Las Condes, Metropolitana, Chile | 0.3925 | 2026-12-30 |
| [Back End Software Engeneer](https://falabella.airavirtual.com/offer/635685/detail) | Seguros Falabella | Las Condes, Metropolitana, Chile | 0.3917 | 2026-12-28 |
| [Jefe/a de Alianzas](https://falabella.airavirtual.com/offer/635278/detail) | Banco Falabella | Las Condes, Metropolitana, Chile | 0.3909 | 2026-12-24 |
| [Coordinador/a de Ventas, Full Time, Mango Falabella Viña Mall](https://falabella.airavirtual.com/offer/636103/detail) | Falabella Retail | Viña del Mar, Valparaíso, Chile | 0.3906 | 2026-12-30 |
| [Back End Software Engeneer](https://falabella.airavirtual.com/offer/635684/detail) | Seguros Falabella | Las Condes, Metropolitana, Chile | 0.3893 | 2026-12-28 |
| [Back End Software Engeneer](https://falabella.airavirtual.com/offer/635686/detail) | Seguros Falabella | Las Condes, Metropolitana, Chile | 0.3887 | 2026-12-28 |
| [Asistente de Ventas PT 30 HRS \| JJO \| Vespucio](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15816?c=cencosud) | cencosud | Santiago, REGIÓN METROPOLITANA, CL | 0.3876 | 2026-12-29 |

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
