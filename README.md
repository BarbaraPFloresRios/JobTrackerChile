[![Scrape Jobs](https://github.com/BarbaraPFloresRios/JobTrackerChile/actions/workflows/scrape_jobs.yml/badge.svg)](https://github.com/BarbaraPFloresRios/JobTrackerChile/actions/workflows/scrape_jobs.yml)

# Chile JobTracker

# Latest Jobs

_Updated automatically from `data/recent_jobs.csv`._

| Title | Company | Location | Similarity | First Seen |
|---|---|---|---:|---|
| [🚀 Performance & Media Manager \| Paris](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15753?c=cencosud) | cencosud | Santiago, REGION METROPOLITANA, CL | 0.5552 | 2026-12-18 |
| [Subgerente Marketing Digital Easy.cl](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15755?c=cencosud) | cencosud | Santiago, REGION METROPOLITANA, CL | 0.5294 | 2026-12-21 |
| [Especialista Engagement](https://postulawalmartchile.cl/vacantes/4592674) | Walmart Chile | Huechuraba, Metropolitana | 0.5083 | 2026-12-21 |
| [Senior Product Owner](https://falabella.airavirtual.com/offer/635030/detail) | Falabella Retail | Las Condes, Metropolitana, Chile | 0.5069 | 2026-12-23 |
| [Product Specialist](https://falabella.airavirtual.com/offer/635015/detail) | Falabella Retail | Las Condes, Metropolitana, Chile | 0.5065 | 2026-12-18 |
| [CX Business Partner](https://postulawalmartchile.cl/vacantes/4591387) | Walmart Chile | Huechuraba, Metropolitana | 0.5031 | 2026-12-18 |
| [Especialista Sr Acquisition](https://postulawalmartchile.cl/vacantes/4594558) | Walmart Chile | Huechuraba, Metropolitana | 0.5021 | 2026-12-23 |
| [Junior Brand Manager - Data Analytics &amp; Insights](https://www.beiersdorf.com/career/jobs/638c31d258e10c58ee4c05b161ea25ea) | Beiersdorf S.A. | Santiago de Chile | 0.4995 | 2026-12-22 |
| [Product Owner](https://falabella.airavirtual.com/offer/635016/detail) | Falabella Retail | Las Condes, Metropolitana, Chile | 0.4959 | 2026-12-22 |
| [Subgerente CX BP Físico](https://postulawalmartchile.cl/vacantes/4591361) | Walmart Chile | Huechuraba, Metropolitana | 0.4933 | 2026-12-18 |
| [Especialista de Ciencia de Datos y Analítica - Marketplace](https://mercadolibre.eightfold.ai/careers/job/46210132) | mercadolibre | Santiago,Chile | 0.4720 | 2026-12-18 |
| [Analistas de Contract Management & Market Intelligence](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15766?c=cencosud) | cencosud | Santiago, REGION METROPOLITANA, CL | 0.4708 | 2026-12-22 |
| [Líder de Lifecycle](https://postulawalmartchile.cl/vacantes/4592696) | Walmart Chile | Huechuraba, Metropolitana | 0.4700 | 2026-12-21 |
| [Asistente de Visual, FT42 Hrs, Falabella Calama](https://falabella.airavirtual.com/offer/634805/detail) | Falabella Retail | Calama, Antofagasta, Chile | 0.4698 | 2026-12-18 |
| [Product Manager - Licores](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15777?c=cencosud) | cencosud | Santiago, REGION METROPOLITANA, CL | 0.4683 | 2026-12-23 |
| [Lider Partnerships](https://postulawalmartchile.cl/vacantes/4594521) | Walmart Chile | Huechuraba, Metropolitana | 0.4664 | 2026-12-23 |
| [Ingeniero Continuidad Operacional Senior](https://postulawalmartchile.cl/vacantes/4594803) | Walmart Chile | Huechuraba, Metropolitana | 0.4620 | 2026-12-24 |
| [People Business Partner Supervisor para Mercado Envíos](https://mercadolibre.eightfold.ai/careers/job/45620986) | mercadolibre | Región Metropolitana de Santiago,Chile | 0.4574 | 2026-12-21 |
| [Procurement Engagement Analyst Sr](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15764?c=cencosud) | cencosud | Santiago, REGION METROPOLITANA, CL | 0.4475 | 2026-12-22 |
| [Project Manager Revenue Management](https://falabella.airavirtual.com/offer/635176/detail) | Falabella Retail | Las Condes, Metropolitana, Chile | 0.4352 | 2026-12-24 |
| [Product Manager Reclamos y Solicitudes](https://falabella.airavirtual.com/offer/635281/detail) | Banco Falabella | Las Condes, Metropolitana, Chile | 0.4324 | 2026-12-24 |
| [Paid Media Senior](https://falabella.airavirtual.com/offer/635021/detail) | Seguros Falabella | Las Condes, Metropolitana, Chile | 0.4262 | 2026-12-23 |
| [Brand Manager ](https://forus.trabajando.cl/trabajo-empleo/brand-manager/trabajo/6164012) | Forus S.A. | Las Condes, Metropolitana de Santiago | 0.4217 | 2026-12-21 |
| [Supervisor(a) Control Caja-Recepción Retail - X Región](https://smu.trabajando.cl/trabajo-empleo/supervisor-a-control-caja-recepcion-retail-x-region/trabajo/6163260) | SMU | Puerto Montt, Los Lagos | 0.4209 | 2026-12-18 |
| [Product Manager Productos Financieros y Retencion de clientes](https://smu.trabajando.cl/trabajo-empleo/product-manager-productos-financieros-y-retencion-de-clientes/trabajo/6163490) | SMU | Las Condes, Metropolitana de Santiago | 0.4136 | 2026-12-21 |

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
