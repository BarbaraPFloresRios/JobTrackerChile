[![Scrape Jobs](https://github.com/BarbaraPFloresRios/JobTrackerChile/actions/workflows/scrape_jobs.yml/badge.svg)](https://github.com/BarbaraPFloresRios/JobTrackerChile/actions/workflows/scrape_jobs.yml)

# Chile JobTracker

# Latest Jobs

_Updated automatically from `data/recent_jobs.csv`._

| Title | Company | Location | Similarity | First Seen |
|---|---|---|---:|---|
| [Product Manager Ecommerce Junior](https://postulawalmartchile.cl/vacantes/4587984) | Walmart Chile | Huechuraba, Metropolitana | 0.5438 | 2026-12-15 |
| [Product Manager Ecommerce Junior](https://postulawalmartchile.cl/vacantes/4588009) | Walmart Chile | Huechuraba, Metropolitana | 0.5377 | 2026-12-16 |
| [Especialista de Engagement & Growth](https://mercadolibre.eightfold.ai/careers/job/46112397) | mercadolibre | Buenos Aires,Argentina; Santiago, Santiago Metropolitan Region, CL | 0.5100 | 2026-12-17 |
| [Analista Senior Marketing Cencosud Media](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15718?c=cencosud) | cencosud | Santiago, REGION METROPOLITANA, CL | 0.5053 | 2026-12-15 |
| [Senior Engagement Manager, AWS Professional Services](https://www.amazon.jobs/en/jobs/10631982/senior-engagement-manager-aws-professional-services) | amazon | CL, RM, Comuna De Providencia | 0.5020 | 2026-12-17 |
| [Product Manager Marketing](https://smu.trabajando.cl/trabajo-empleo/product-manager-marketing/trabajo/6161567) | SMU | Las Condes, Metropolitana de Santiago | 0.4743 | 2026-12-15 |
| [UX Designer expert](https://falabella.airavirtual.com/offer/633997/detail) | Falabella Retail | Las Condes, Metropolitana, Chile | 0.4698 | 2026-12-12 |
| [Jefe de Experiencia de Clientes B2B](https://falabella.airavirtual.com/offer/634221/detail) | Mallplaza | Huechuraba, Metropolitana, Chile | 0.4623 | 2026-12-17 |
| [Customer Analytics Translator](https://bci.trabajando.cl/trabajo-empleo/customer-analytics-translator/trabajo/6160861) | Banco Crédito e Inversiones | Santiago, Metropolitana de Santiago | 0.4574 | 2026-12-12 |
| [Client Partner, CPG, Ads](https://jobs.uber.com/en/jobs/305626/) | uber | Santiago, Chile | 0.4552 | 2026-12-12 |
| [Gerente de Estrategia en Campañas Comerciales y Promociones - Markteplace](https://mercadolibre.eightfold.ai/careers/job/46180023) | mercadolibre | Región Metropolitana de Santiago,Chile | 0.4548 | 2026-12-17 |
| [Shopper Marketing Lead](https://wd3.myworkdaysite.com/recruiting/mdlz/External/job/Santiago-Chile/Shopper-Marketing-Lead_R-183541) | Mondelez | Santiago, Chile | 0.4394 | 2026-12-15 |
| [Analista Pricing](https://postulawalmartchile.cl/vacantes/4589268) | Walmart Chile | Quilicura, Metropolitana | 0.4391 | 2026-12-16 |
| [Project Manager Logística Cliente](https://falabella.airavirtual.com/offer/633966/detail) | Falabella Retail | San Bernardo, Metropolitana, Chile | 0.4383 | 2026-12-16 |
| [Especialista de Tráfico y Visibilidad - Cross Border Trade](https://mercadolibre.eightfold.ai/careers/job/46049471) | mercadolibre | Región Metropolitana de Santiago,Chile | 0.4312 | 2026-12-12 |
| [CS&L Sr Digital Expert](https://wd3.myworkdaysite.com/recruiting/mdlz/External/job/Plant---Lima-Peru/CS-L-Sr-Digital-Expert_R-184364) | Mondelez | Plant - Lima, Peru | 0.4283 | 2026-12-15 |
| [Desarrollador FullStack F Retail](https://falabella.airavirtual.com/offer/634653/detail) | Falabella Corporativo | Santiago, Metropolitana, Chile | 0.4251 | 2026-12-17 |
| [Analista Senior O2C \| Cobranzas & Analytics](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15722?c=cencosud) | cencosud | Santiago, REGIÓN METROPOLITANA, CL | 0.4207 | 2026-12-15 |
| [Data quality specialist](https://falabella.airavirtual.com/offer/634136/detail) | Mallplaza | Huechuraba, Metropolitana, Chile | 0.4169 | 2026-12-15 |
| [Analista Senior de Inteligencia Competitiva - Mercado Envíos](https://mercadolibre.eightfold.ai/careers/job/46145842) | mercadolibre | Región Metropolitana de Santiago,Chile | 0.4155 | 2026-12-16 |
| [Counter Manager Beauty F, Full Time, Falabella Antofagasta](https://falabella.airavirtual.com/offer/634142/detail) | Falabella Retail | Antofagasta, Antofagasta, Chile | 0.4069 | 2026-12-12 |
| [Ejecutivo/a Pool Pyme - Osorno](https://bci.trabajando.cl/trabajo-empleo/ejecutivo-a-pool-pyme-osorno/trabajo/6160487) | Banco Crédito e Inversiones | Osorno, Los Lagos | 0.4052 | 2026-12-12 |
| [Director Visual \| Paris Melipilla](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15717?c=cencosud) | cencosud | Melipilla, REGIÓN METROPOLITANA, CL | 0.4035 | 2026-12-14 |
| [Senior FullStack Software Engineer](https://falabella.airavirtual.com/offer/634815/detail) | Falabella Corporativo | Santiago, Metropolitana, Chile | 0.4034 | 2026-12-17 |
| [Analista Senior de Cobranzas](https://cencosud.csod.com/ux/ats/careersite/5/home/requisition/15724?c=cencosud) | cencosud | Santiago, REGIÓN METROPOLITANA, CL | 0.3995 | 2026-12-15 |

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
