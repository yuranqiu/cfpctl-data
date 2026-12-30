# cfpctl-data

Conference deadline data for [cfpctl](https://github.com/yuranqiu/cfpctl).

## Structure

```
*.yaml          # Conference data files (one per CCF category)
full_refresh.py # Script to refresh all data from ccfddl
import_accept_rates.py # Script to import acceptance rates
clean_tbd.py    # Clean TBD entries
clean_no_deadline.py # Clean entries without deadlines
```

## Data Format

Each YAML file contains a list of conferences:

```yaml
- name: NeurIPS
  slug: neurips
  rank:
    ccf: A
    core: A*
  fields: [ai, ml]
  homepage: https://neurips.cc
  verified: true
  accept_rate: "24.5%(5290/21575 25')"
  cycles:
    - name: "2026"
      abstract: "2026-05-04T23:59:59-12:00"
      deadline: "2026-05-06T23:59:59-12:00"
      notification: "2026-09-24"
```

## Contributing

1. Edit the appropriate YAML file
2. Run `cfpctl validate --data-dir .` in this repository.
3. Submit a PR with the official schedule URL for each changed date. Identify the edition, round, track and time zone. Keep uncertain fields for manual review.

The daily workflow in [cfpctl](https://github.com/yuranqiu/cfpctl/actions/workflows/daily-update.yml) proposes changes on a dedicated branch. This repository runs the pinned Go validator on pull requests and pushes to main. The reviewed schedules and source links for the first release are in [PR #1](https://github.com/yuranqiu/cfpctl-data/pull/1).

## License

MIT
