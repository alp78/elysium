<p align="center">
  <img src="quartz/static/elysium_logo1.png" alt="Elysium" width="280" />
</p>

# Elysium

Elysium is a knowledge base on data engineering, published as a website: [alp78.github.io/elysium](https://alp78.github.io/elysium/). Its 533 Markdown pages cover the tools and methods of a data platform, from the command line to monitoring, with a section on financial markets.

## Subjects

**Shell, programming languages and queries**

- [Shell](https://alp78.github.io/elysium/01-Shell/moc-shell): file processing, scripting and system operations
- [Programming languages](https://alp78.github.io/elysium/02-Programming-Languages/moc-programming-languages): the same subjects in Python and in C#
- [DataFrames](https://alp78.github.io/elysium/03-Dataframes/moc-dataframes): Pandas and Polars side by side
- [Database queries](https://alp78.github.io/elysium/05-DB-Queries/moc-db-queries): SQL Server, BigQuery and Firestore

**Databases and infrastructure**

- [SQL Server](https://alp78.github.io/elysium/04-Databases/moc-sql-server): administration, query optimization and pipeline patterns
- [PostgreSQL](https://alp78.github.io/elysium/04-Databases/moc-postgresql): cluster operations, storage and query planner
- [Google Cloud](https://alp78.github.io/elysium/06-GCP/moc-gcp): compute, storage, security and cost management
- [Terraform](https://alp78.github.io/elysium/07-Terraform/moc-terraform): HCL, Google Cloud resources and reusable blocks
- [Docker](https://alp78.github.io/elysium/09-Docker/moc-docker): containers, images and Docker Compose

**Transformation, orchestration and architecture**

- [dbt](https://alp78.github.io/elysium/11-dbt/moc-dbt): models, tests, macros and adapters
- [Orchestration](https://alp78.github.io/elysium/12-Orchestration/moc-orchestration): Airflow, Dagster and scheduling
- [Data architecture](https://alp78.github.io/elysium/14-Data-Architecture/moc-data-architecture): pipeline patterns, data modeling and decision frameworks

**Delivery and operations**

- [Git](https://alp78.github.io/elysium/08-Git/moc-git): daily work, branches, collaboration and recovery
- [GitHub Actions](https://alp78.github.io/elysium/10-CICD/moc-github-actions): workflows for tests, deployments and data pipelines
- [Observability](https://alp78.github.io/elysium/13-Observability/moc-observability): Datadog and Google Cloud monitoring
- [DataOps](https://alp78.github.io/elysium/15-DataOps/moc-dataops): principles, team organization and self-service platforms

**Artificial intelligence and finance**

- [AI and prompts](https://alp78.github.io/elysium/16-AI-and-Prompts/moc-ai-and-prompts): prompt engineering, LLM pipelines and output validation
- [Financial domain](https://alp78.github.io/elysium/17-Financial-Domain/moc-financial-domain): market analysis, scoring methods and regulation

## Navigation on the site

- Each subject opens on an index page that lists its contents.
- The search covers the whole knowledge base.
- Links between pages show a preview, and each page lists the pages that refer to it.
- A graph shows the links around the current page.

## Git examples

The Git and GitHub Actions pages use a companion repository, [git-lab](https://github.com/alp78/git-lab), where the commands and workflows can be tried without risk to a real project.

## Local preview

The site needs Node.js 22 or later and Python 3.

```bash
git clone https://github.com/alp78/elysium
cd elysium
npm ci
python3 scripts/extract-vault-manifest.py
npx quartz build --serve
```

Open <http://localhost:8080> in your browser. The page reloads after each change in the folder `content`.

## Repository structure

- `content/`: the pages, one folder per subject
- `quartz.config.ts` and `quartz.layout.ts`: site configuration and page layout
- `quartz/`: site generator, with the images of the site in `quartz/static/`
- `scripts/`: extraction of the page list before the build
- `docs/`: documentation of Quartz, from the original project

A push to the branch `v4` builds the site and publishes it on GitHub Pages.

## Credits and licence

The site is built with [Quartz](https://quartz.jzhao.xyz/), a generator by Jacky Zhao published under the [MIT licence](LICENSE.txt).
