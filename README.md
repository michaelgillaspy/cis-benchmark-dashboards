# CIS Benchmark Compliance Dashboards

A zero-dependency static web app for tracking CIS (Center for Internet Security) benchmark
implementation status across an endpoint fleet. A landing page summarises every benchmark;
clicking through opens a full dashboard with filtering, search, detail modals, and CSV export.

Deployed via GitHub Pages — no build step, no framework, no server-side component.

**Live demo:** enable GitHub Pages on this repo (Settings → Pages → Deploy from a branch → `main` / root).

> **About the data in this repo**
> The benchmark files under `benchmarks/` are **synthetic demo data written for this repository**.
> They mirror the schema the app consumes but contain no CIS Benchmark content and no real
> compliance results. CIS Benchmarks are copyrighted and distributed under the CIS Terms of Use;
> to use this dashboard with real benchmarks, generate your own data files locally and keep them
> in a private repository.

## Features

- **Landing page** — summary card per benchmark with live implementation statistics computed from the data files
- **Interactive dashboard** — colour-coded compliance status per recommendation
- **Dual-level tracking** — separate handling of Level 1 (L1) and Level 2 (L2) controls
- **Filtering and search** — by security level, implementation status, and free text across control number, title, and description
- **Detail modals** — description, rationale, impact, audit procedure, and remediation, with code blocks rendered from an inline delimiter format
- **CSV export** — dump the current filtered view for reporting
- **Responsive** — usable on desktop and mobile
- **Auto-manifest** — a GitHub Action rebuilds `manifest.json` whenever a benchmark file is pushed, so adding a benchmark is a one-file commit

## Implementation status categories

| Status | Colour | Meaning |
| --- | --- | --- |
| Implemented | Green | Control is fully in place |
| Not Implemented | Red | Control is not in place |
| Partially Implemented | Orange | Control is partially in place |
| To Review | Yellow | Needs a decision or further investigation |
| Unknown | Gray | Status not documented |

## Repository structure

```
index.html                              # landing page + dashboard (single file, vanilla HTML/CSS/JS)
manifest.json                           # auto-generated benchmark registry
.github/workflows/update-manifest.yml   # rebuilds manifest.json on push
benchmarks/
  demo-web-browser/Demo_Web_Browser.json
  demo-windows-workstation/Demo_Windows_Workstation.json
```

## Adding a benchmark

1. Create a folder under `benchmarks/` (e.g. `benchmarks/my-benchmark/`).
2. Drop a `.json` file in it — any filename works.
3. Push to `main`.

The Action discovers the first `.json` in each folder, reads its `document_title`, rewrites
`manifest.json`, and commits the result. The landing page picks it up on the next page load.
You never edit `manifest.json` by hand.

## Data schema

```json
{
  "document_title": "Benchmark Title",
  "document_version": "v1.0.0 - 01-15-2026",
  "recommendations": [
    {
      "Number": "1.1",
      "Level": "(L1)",
      "Title": "Control title",
      "Compliance Status": "Implemented",
      "Reasoning": "Why this status was chosen",
      "Related Policies": "Policy or profile names that enforce it",
      "Profile Applicability": "• Level 1",
      "Description": "What the control does",
      "Rationale": "Why it matters",
      "Impact": "What breaks if you apply it",
      "Audit": "How to verify, with ||CODE||code blocks||CODE||",
      "Remediation": "How to apply it",
      "Default Value": "Out-of-box value",
      "References": "Further reading"
    }
  ]
}
```

### Code blocks

Wrap code inside any text field with the `||CODE||` delimiter so it survives JSON encoding and
renders as a code block:

```
||CODE||Get-MpComputerStatus||CODE||
```

### Accepted `Compliance Status` values

| Written as | Renders as |
| --- | --- |
| `Yes`, `Implemented` | Implemented |
| `No`, `Not Implemented` | Not Implemented |
| `Partial`, `Partially`, `Partially Implemented` | Partially Implemented |
| `To Review` | To Review |
| anything else | Unknown |

## Local development

```bash
python -m http.server 8000
# http://localhost:8000
```

There is no build or bundle step — the committed files are exactly what GitHub Pages serves.

## Browser support

Chrome/Edge, Firefox, Safari (current versions), plus mobile Safari and Chrome.

## Acknowledgments

CIS (Center for Internet Security) for the benchmark standards this tool is designed to track.
This project is not affiliated with or endorsed by CIS.

## License

MIT — see [LICENSE](LICENSE).
