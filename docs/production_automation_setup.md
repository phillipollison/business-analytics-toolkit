# Local API automation setup

[README](../README.md) · [Automation runner](../automation/run_daily.py)

This is a local automation walkthrough, not a managed production orchestration system.

1. Clone the repository, create a virtual environment, and install requirements.
2. Review [the example configuration](../automation/configs/config.example.json). Use only an endpoint you are authorized to query; do not commit secret headers or tokens.
3. From the repository root, run:

```bash
python -m automation.run_daily --config automation/configs/config.example.json
```

4. Inspect local output CSV/XLSX files, validation issues, source errors and the run summary.
5. Verify the lock file is cleared when the run completes. If a lock remains, confirm no run is active before cleaning up; inspect logs rather than blindly deleting it.

### Scheduling

The existing [cron installer](../scripts/install_clean0ps_cron.sh) is a developer-local convenience script with a machine-specific path. Review it and use your own absolute project and interpreter paths before installing a schedule. A scheduler is optional; the manual command is the reproducible starting point. Do not run the installer merely to review the code.

Local output, privacy and log hygiene remain the operator's responsibility. Keep credentials in your environment or an approved secret mechanism, not in repository examples.
