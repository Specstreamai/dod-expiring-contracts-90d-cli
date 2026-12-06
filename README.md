# DoD Expiring Federal Contracts Next 90 Days 2026

Open source MIT Python CLI and 50 row zero PII CSV sample from the live SpecStream `expiring-gov-contract-lists` catalog, covering **56,922 verified records** in the full dataset.

* **Full downloadable CSV dataset (56,922 rows, $15 to $99 instant CSV export or $49/month Monthly Pro Pass for 5,000 rows/month):** [https://specstream.ai/data/expiring-gov-contract-lists/department-of-defense-next-90-days](https://specstream.ai/data/expiring-gov-contract-lists/department-of-defense-next-90-days)
* **Browse all expiring gov contract lists datasets:** [https://specstream.ai/data/expiring-gov-contract-lists](https://specstream.ai/data/expiring-gov-contract-lists)
* **Live API and MCP server ($2 free credit, no card required):** [https://specstream.ai/app](https://specstream.ai/app)

## Usage

```bash
python3 cli.py --limit 10
python3 cli.py --search cloud --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "DoD Expiring Federal Contracts Next 90 Days 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `award_id` | Verified field from the live SpecStream expiring gov contract lists dataset |
| `contractor` | Verified field from the live SpecStream expiring gov contract lists dataset |
| `uei` | Verified field from the live SpecStream expiring gov contract lists dataset |
| `agency` | Verified field from the live SpecStream expiring gov contract lists dataset |
| `naics` | Verified field from the live SpecStream expiring gov contract lists dataset |
| `naics_sector` | Verified field from the live SpecStream expiring gov contract lists dataset |
| `city` | Verified field from the live SpecStream expiring gov contract lists dataset |
| `state_name` | Verified field from the live SpecStream expiring gov contract lists dataset |
| `exp_date` | Verified field from the live SpecStream expiring gov contract lists dataset |
| `potential_value` | Verified field from the live SpecStream expiring gov contract lists dataset |
| `source_url` | Verified field from the live SpecStream expiring gov contract lists dataset |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
