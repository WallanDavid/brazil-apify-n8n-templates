# Brazil Data Automation — Ready-to-Import n8n Templates (CNPJ, Gupy, InfoJobs)

Free, importable **n8n workflows** to automate Brazilian company enrichment and job monitoring using low-cost, zero-proxy **Apify Store Actors** (Pay-Per-Event, no actor-start fees).

## Included Workflows

| Workflow File | Apify Actor | Pricing | What It Returns |
| --- | --- | --- | --- |
| [`workflows/cnpj_enrichment_n8n.json`](workflows/cnpj_enrichment_n8n.json) | **[Brazil CNPJ Scraper & Validator](https://apify.com/wallandavid/brazil-cnpj-pj-lookup)** | **`$0.80 / 1,000`** valid CNPJs | Razao Social, Nome Fantasia, status, porte, natureza juridica, capital social, primary & secondary CNAEs, full PJ address (4 public Receita Federal mirrors, LGPD-safe PJ-only) |
| [`workflows/gupy_remote_jobs_n8n.json`](workflows/gupy_remote_jobs_n8n.json) | **[Brazil Gupy Jobs Scraper](https://apify.com/wallandavid/brazil-gupy-jobs-scraper)** | **`$0.90 / 1,000`** unique jobs | Job ID, title, company, URL, workplace type (`remote`/`hybrid`/`on-site`), city/state, deadline, published date |
| [`workflows/infojobs_monitor_n8n.json`](workflows/infojobs_monitor_n8n.json) | **[Brazil InfoJobs Scraper](https://apify.com/wallandavid/brazil-infojobs-scraper)** | **`$0.90 / 1,000`** unique jobs | Job ID, title, company, location, salary, modality, published date, URL |

## Quick Setup (2 Minutes)

1. Open **n8n** → **Workflows** → **Import from File**.
2. Pick any JSON file from `workflows/`.
3. Set your environment variable `APIFY_TOKEN` (from Apify Console → Settings → Integrations).
4. Click **Execute workflow** (or enable the daily schedule trigger).

## cURL Examples

### Bulk CNPJ Lookup (LGPD-safe, PJ-only)
```bash
curl -X POST "https://api.apify.com/v2/acts/wallandavid~brazil-cnpj-pj-lookup/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"cnpjs": ["00.000.000/0001-91", "33.000.167/0001-01"], "includeSecondaryCnaes": true}'
```

### Gupy Remote Jobs Search
```bash
curl -X POST "https://api.apify.com/v2/acts/wallandavid~brazil-gupy-jobs-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"terms": ["desenvolvedor", "python"], "workplaceTypes": ["remote"], "maxJobs": 25}'
```

### InfoJobs Brazil Search
```bash
curl -X POST "https://api.apify.com/v2/acts/wallandavid~brazil-infojobs-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"terms": ["desenvolvedor python"], "maxPagesPerTerm": 2, "maxJobs": 40}'
```

---

## Automação de Dados do Brasil no n8n (Português)

Templates prontos para importar no **n8n** (e exemplos `cURL` compatíveis com Make/Zapier/Python):

* **Consulta de CNPJ em lote (`$0,80 / 1.000`):** https://apify.com/wallandavid/brazil-cnpj-pj-lookup — 4 fontes públicas (`MinhaReceita` → `BrasilAPI` → `OpenCNPJ` → `ReceitaWS`), até 500 CNPJs/execução, LGPD-safe (somente dados públicos PJ).
* **Vagas Gupy (`$0,90 / 1.000`):** https://apify.com/wallandavid/brazil-gupy-jobs-scraper — filtro por `remote`, `hybrid`, `on-site` e estado.
* **Vagas InfoJobs BR (`$0,90 / 1.000`):** https://apify.com/wallandavid/brazil-infojobs-scraper — busca por palavra-chave com paginação, salário e modalidade.

## Bonus: SEO, GEO & AEO Technical Auditor
Need to audit AI crawlers (`GPTBot`, `ClaudeBot`, `PerplexityBot`), JSON-LD schemas, canonicals, and headings?
* https://apify.com/wallandavid/seo-aeo-auditor (`$0.01 / page`)

## License
MIT
