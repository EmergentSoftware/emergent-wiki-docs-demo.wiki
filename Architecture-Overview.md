_Architecture_ · [Edit source](https://github.com/EmergentSoftware/emergent-wiki-docs-demo/edit/main/docs/Architecture/Overview.md)

The platform follows a medallion layout. Each layer has one job and one owner.

```mermaid
flowchart LR
    src[Source systems<br/>CRM, ERP, events] --> bronze[(Bronze<br/>raw copies)]
    bronze --> silver[(Silver<br/>cleaned, conformed)]
    silver --> gold[(Gold<br/>business models)]
    gold --> bi[Reports and<br/>semantic models]
```

- **Bronze** keeps an untouched copy of every load, so any downstream table can be rebuilt.
- **Silver** applies types, deduplication and conformed keys.
- **Gold** holds the business-facing models. See [Gold layer](Gold).

This page shares its file name with three other `Overview.md` pages in other folders. Azure DevOps wikis and MkDocs both handle that, because the folder is part of the path. A flat GitHub Wiki would not.
