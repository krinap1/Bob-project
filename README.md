# Bob-project
# Deal Expiry Radar

Proactively notifies sellers when their open opportunities are approaching close — entirely from an exported pipeline file. No live CRM access required.

---

## Architecture

```
inbox/
  pipeline.csv  ──→  [Ingest]  ──→  [Rule Engine]  ──→  [Dedup/Snooze]  ──→  [Notify]
                         │                                                        │
                    validate schema                                       email / Slack / Teams
                    skip bad rows
```

```
deal_expiry_radar/
├── __main__.py              # CLI entry point
├── agent.py                 # Orchestrator + scheduler + health check
├── config/
│   ├── __init__.py          # Config loader (env-var expansion)
│   └── settings.yaml        # All knobs: windows, channels, SMTP, schedule
├── ingest/
│   └── __init__.py          # CSV / XLSX parser + schema validation
├── engine/
│   └── __init__.py          # Filter → flag → rank → group
├── notifications/
│   └── __init__.py          # Email (HTML+plain), Slack Block Kit, Teams Adaptive Card
├── tracking/
│   └── __init__.py          # Dedup state + snooze + mark-handled (JSON file)
├── tests/
│   └── test_radar.py        # Unit tests (ingest, engine, dedup)
├── samples/
│   ├── pipeline_sample.csv            # Sample input file
│   ├── sample_notification_email.txt  # Sample email output
│   ├── sample_notification_slack.json # Sample Slack Block Kit payload
│   └── sample_notification_teams.json # Sample Teams Adaptive Card payload
├── logs/                    # health.json + radar.log (auto-created)
└── requirements.txt
```

---

## Quick Start

### 1. Install

```bash
pip install -r deal_expiry_radar/requirements.txt
```

### 2. Configure

Copy and edit `deal_expiry_radar/config/settings.yaml`. Secrets are read from environment variables:

```bash
export SMTP_HOST=smtp.example.com
export SMTP_USER=relay@example.com
export SMTP_PASSWORD=secret
export SLACK_BOT_TOKEN=xoxb-...
export TEAMS_WEBHOOK_BOB=https://...
```

### 3. Drop a pipeline file

```bash
cp deal_expiry_radar/samples/pipeline_sample.csv inbox/
```

**Required columns:** `opportunity_name`, `owner_name`, `owner_email`, `amount`, `close_date`, `stage`

Rows with a missing/unparseable `close_date` or blank `owner_email` are skipped and logged.

### 4. Run

```bash
# One-shot scan
python -m deal_expiry_radar run

# Daemon (runs every day at configured time)
python -m deal_expiry_radar schedule
```

---

## Controls

### Expiry windows

Edit `windows` in `settings.yaml`:

```yaml
windows:
  - label: "7-day"
    days: 7
  - label: "14-day"
    days: 14
  - label: "30-day"
    days: 30
```

### Notification channel per owner

```yaml
default_channel: "email"   # fallback

owner_channel_overrides:
  alice@example.com: "slack"
  bob@example.com: "teams"
```

### Snooze a deal (CLI)

```bash
python -m deal_expiry_radar snooze \
    --owner alice@example.com \
    --deal "Acme Corp - Platform License" \
    --days 5
```

### Mark a deal as handled (permanent silence)

```bash
python -m deal_expiry_radar handled \
    --owner alice@example.com \
    --deal "Acme Corp - Platform License"
```

### Schedule

```yaml
schedule:
  cron: "0 7 * * *"        # 07:00 server local time, daily
  timezone: "America/New_York"
```

For production, wire `python -m deal_expiry_radar run` to a system cron job or Kubernetes CronJob.

---

## Deduplication logic

A deal is re-alerted only when it moves into a **tighter urgency bucket**:

| Last alerted at | Current bucket | Action |
|-----------------|---------------|--------|
| 30-day          | 30-day        | ⏭ Skip |
| 30-day          | 14-day        | ✅ Alert |
| 14-day          | 7-day         | ✅ Alert |
| 7-day           | 7-day         | ⏭ Skip |

State is stored in `tracking/state.json`.

---

## Health check

After every run, `logs/health.json` is updated:

```json
{
  "last_run": "2025-07-28T07:00:01Z",
  "last_successful_scan": "2025-07-28T07:00:01Z",
  "rows_processed": 12,
  "deals_flagged": 7,
  "notifications_sent": 5,
  "status": "ok",
  "detail": ""
}
```

If ingest fails (file missing, bad format, missing columns), the admin email is alerted immediately.

---

## Running tests

```bash
cd deal_expiry_radar
pip install pytest
pytest tests/ -v
```

---

## Phase Two (not yet built)

- Accept optional `renewal_risk_probability` and `recommended_action` columns in the pipeline export.
- Factor renewal-risk score into the urgency ranking (risk-adjusted sort).
- Surface recommended actions from the CRM export instead of generating them heuristically.

---

## Sample notifications

| Channel | File |
|---------|------|
| Email (plain text) | `samples/sample_notification_email.txt` |
| Slack Block Kit (JSON) | `samples/sample_notification_slack.json` |
| Teams Adaptive Card (JSON) | `samples/sample_notification_teams.json` |
