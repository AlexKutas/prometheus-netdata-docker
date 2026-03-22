# Contributing

## Dashboard Naming

- Stable versions: `*_vN.json` (example: `netdata_system_overview_v1.json`)
- Experimental/tuned: `*_vN_M_label.json` (example: `..._v1_1_tuned.json`)

## Change Rules

- Do not overwrite stable files with experimental changes.
- Prefer adding a new file version for major visual/query changes.
- Keep datasource input as `DS_PROMETHEUS`.
- Keep `uid` unique per dashboard file.

## Validation Checklist

- Dashboard imports in Grafana without errors.
- PromQL queries return data for target environment.
- Panel units are set and readable.
- Variables (`instance`, `container_name`) work as expected.

