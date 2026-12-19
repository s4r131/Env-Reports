<div align="center">

# Cal State LA Environmental Reports Dashboard

**An interactive dashboard for viewing environmental health and safety reports for California State University, Los Angeles campus buildings.**

SharePoint · Power Automate · GitHub Pages

</div>

---

## Overview

This dashboard provides a searchable, filterable index of environmental assessment reports across Cal State LA facilities. Reports can be filtered by building, hazard type, report type, and year.

- **Filters:** Filter reports by building, hazard type, report type, and year.
- **Search:** Search by report title or building.
- **Sortable Columns:** Click a column heading to sort.
- **Report Links:** Direct links to report documents.
- **Mobile-Friendly Layout:** Works on phones and tablets as well as desktops.

**The data in this repository is encrypted. The dashboard is meant to be viewed from the campus SharePoint site.**

## Workflow

```mermaid
flowchart LR
  L["SharePoint list<br/>Reports"] --> F["Power Automate<br/>flow"]
  F --> N["Encryption<br/>GitHub Actions"]
  N -->|"encrypted"| D[("data.json")]
  subgraph GP["GitHub Pages · Env-Reports"]
    D --> P["index.html"]
  end
  E["SharePoint page<br/>Embed web part"] --> P
```

1. Reports are kept in SharePoint.
2. A Power Automate flow sends the latest reports to be published.
3. The data is encrypted before it reaches this repository.
4. The dashboard opens the data and is shown on a Cal State LA SharePoint page.

## Contact

For questions about environmental reports, contact the Cal State LA Environmental Health & Safety office.

## License

Copyright (c) 2026 California State University, Los Angeles. Released under the [MIT License](LICENSE).
