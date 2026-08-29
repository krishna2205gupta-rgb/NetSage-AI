# NetSage AI

NetSage AI is a demo troubleshooting helper for Cisco-style Packet Tracer/lab networks.
It combines deterministic checks with AI-style diagnosis, then requires human review (`Accepted`, `Edited`, or `Rejected`) for each case.

## Project structure

- `/home/runner/work/NetSage-AI/NetSage-AI/data/cases.csv` - 32 troubleshooting lab cases
- `/home/runner/work/NetSage-AI/NetSage-AI/prompts/diagnose_prompt.md` - structured prompt library with JSON schema + worked examples
- `/home/runner/work/NetSage-AI/NetSage-AI/src/rule_checker.py` - deterministic rule checker CLI
- `/home/runner/work/NetSage-AI/NetSage-AI/src/workflow.py` - end-to-end demo workflow
- `/home/runner/work/NetSage-AI/NetSage-AI/data/human_review_log.csv` - human review statuses + rationale
- `/home/runner/work/NetSage-AI/NetSage-AI/dashboard/summary.csv` - issue/severity/agreement summary

## Quick demo

```bash
python /home/runner/work/NetSage-AI/NetSage-AI/src/rule_checker.py --cases /home/runner/work/NetSage-AI/NetSage-AI/data/cases.csv --limit 3
python /home/runner/work/NetSage-AI/NetSage-AI/src/workflow.py \
  --cases /home/runner/work/NetSage-AI/NetSage-AI/data/cases.csv \
  --reviews /home/runner/work/NetSage-AI/NetSage-AI/data/human_review_log.csv \
  --out /home/runner/work/NetSage-AI/NetSage-AI/outputs \
  --dashboard /home/runner/work/NetSage-AI/NetSage-AI/dashboard
```

## Testing

```bash
python -m unittest discover -s /home/runner/work/NetSage-AI/NetSage-AI/tests -p 'test_*.py'
```
