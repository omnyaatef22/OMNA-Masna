# Masna' · مصنع — predictive maintenance desk

**Live site:** https://omnyaatef22.github.io/OMNA-Masna/
Part of [OMNA Automation Studio](https://omnyaatef22.github.io/OMNA-Automation-Projects/).

Masna' watches a plant's rotating machines and turns early warning signs into planned repairs:

- **Telemetry, every hour.** Vibration sensors (or a gateway) post RMS vibration, spectrum bands (1×, 2×, high frequency), temperature and current to a keyed webhook. Until sensors are fitted, a wear model simulates each machine. Its fault changes the signature the same way the real fault would.
- **Health and remaining life.** Masna' places each reading on the ISO 10816-3 zone scale (A/B/C/D, group 2, rigid foundation) and fits a noise-aware trend line to estimate the days left before zone D. It then gives each machine a 0–100 health score.
- **AI work orders.** When a machine reaches zone C, its health drops or less than a week of life is left, the engine runs classic vibration-signature rules first. Gemini then weighs that evidence and the numbers and writes the work order:
  - the failure mode, with an explanation that cites the readings
  - lockout-tagout steps
  - parts, checked against the stock list
  - priority and due time, set by criticality and remaining life
  - a technician chosen by skill
  - the downtime cost avoided
- **Technician app.** Each technician gets a phone page served by n8n. From it they start and close jobs, confirm the root cause and record the parts used and the downtime. Closing a job updates the stock, puts the machine back in service and emails the planner when parts reach their reorder level.
- **Shift briefing (05:45) and Sunday KPIs.** The KPIs cover MTTR, availability, failure modes and downtime cost avoided.

Every fault type was tested on the website's demo pump. In one test the AI misread cavitation as a bearing defect. The fix was to make the evidence clearer: a more realistic signature, the change from baseline for each signal, and rule-based screening. The story stayed the same.

All data lives in one Google Sheet with these tabs: Assets, Telemetry, WorkOrders, Parts, Technicians, Settings and Errors. Messages go out by email and Telegram. Masna' does not use SMS.

## Workflows (6 · 122 nodes)

| File | What it does |
|---|---|
| `masna-0-setup.json` | Run it once. It creates the sheet with 7 sample machines and 30 h of history, 12 spare parts and 3 technicians plus a demo one. |
| `masna-1-machine-telemetry.json` | Runs the wear model every hour and takes device readings at `POST /webhook/masna-telemetry` (header `x-device-key`). It scores health, works out remaining life and triggers the engine. |
| `masna-2-ai-work-order-engine.json` | Sub-workflow: signature screening, Gemini diagnosis, parts, priority and assignment, then notices. |
| `masna-3-technician-app.json` | `GET /webhook/masna-tech?t=&k=` serves the phone page and `POST /webhook/masna-wo` starts or completes a job. It also updates stock and sends reorder alerts. |
| `masna-4-briefing-kpis-errors.json` | Shift briefing, weekly KPIs and the error workflow. |
| `masna-5-website-live-api.json` | `masna-plant`, `masna-fault` (demo pump only, 10/h), `masna-ask` (20/h). |

### Sensor example
```bash
curl -X POST https://YOUR-N8N/webhook/masna-telemetry \
  -H "x-device-key: <device_key from Settings>" -H "Content-Type: application/json" \
  -d '{"asset_id":"AC-1","vib":3.4,"temp":68.5,"current":131,"band_1x":1.2,"band_2x":0.5,"band_hf":1.5}'
```

## Setup
1. Import every file into n8n. Connect these credentials: Google Sheets OAuth2, Gmail OAuth2, Google Gemini (PaLM) API and Telegram (optional).
2. Run **Masna' 0** and copy the spreadsheet ID it returns. Replace `YOUR_SPREADSHEET_ID` in workflows 1–5 with that ID.
3. Replace `YOUR_ENGINE_WORKFLOW_ID` with the ID of Masna' 2.
4. Set **Masna' 4** as the error workflow of the others.
5. In the **Settings** tab, fill in:
   - `planner_email`
   - `telegram_chat_id`
   - `n8n_base`
   - `site_url`
6. Give each technician the personal link `…/webhook/masna-tech?t=<id>&k=<token>`, using their own `id` and `token`.
7. Publish workflows 1–5.

The plant is a fictional sample in 10th of Ramadan City, and its sensors are simulated. In the sample plant only, a job left open longer than `auto_close_hours` is closed automatically by a fictional night crew, so the demo never stays broken. When n8n is offline, the website shows recorded results from `recorded.json`.

Built with n8n by Omneya.
