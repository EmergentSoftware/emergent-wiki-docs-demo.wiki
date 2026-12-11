_Data Pipelines_ · [Edit source](https://github.com/EmergentSoftware/emergent-wiki-docs-demo/edit/main/docs/Data-Pipelines/Overview.md)

Two kinds of pipelines feed Bronze:

| Pipeline | Schedule | Sources |
|---|---|---|
| Nightly batch | 01:00 UTC | CRM, ERP, finance exports |
| Near real time | Every 5 minutes | Web and app events |

See [Ingestion](Ingestion) for the details and [Deployments](Deployments) for how changes ship.
