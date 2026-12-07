# UK EU Regulated SaaS Subprocessor Directory CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Fresh SaaS Subprocessor Intelligence v2 Directory** (118,923 total rows across SaaS vendor subprocessor and DORA compliance lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "UK EU Regulated SaaS Subprocessor Directory"
```

## Sample Schema

Columns: `company_name`, `domain`, `vendor`, `service_category`, `processed_in`, `auth_label`, `hosting_platform`, `primary_cloud`, `dora_label`, `status`, `source`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/fresh-subprocessor-intel-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
