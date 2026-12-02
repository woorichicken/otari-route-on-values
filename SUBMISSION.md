# Submission

Fill this in, commit it to your public repo, and link the repo on DoraHacks. Your email address
goes in the DoraHacks form, not here: this file is public.

## 1. Fight card

The scored run (`SEED=12345 PRESET=medium ROWS=50`), the same fight that runs in the video. Machine: NVIDIA DGX Spark (GB10, 122 GB unified memory). The team itself loads one 1.93 GB model, so it fits a 16 GB machine.

## Fight card: Otari Fight Night

**route-on-values** beat the stock team by **+40.8 points**: net repair 77.8% vs 37.0% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-11-29T16:42:56+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

### Machine

- OS: Linux 6.17.0-1014-nvidia (aarch64)
- CPU: 
- RAM: 122 GB
- GPU: NVIDIA GB10 ([N/A])
- Ollama 0.32.14, Otari 0.54.0 at http://localhost:18000

### Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 37.0% | **77.8%** (+40.8) |
| Problems fixed | 41 / 81 | 68 / 81 |
| Clean cells broken | 11 | 5 |
| Cells exactly right (reference) | 79.6% | 92.8% |
| Duplicates kept | 0 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 0 |
| Rows a model lost or garbled (kept as-is) | 19 | 0 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 40 | 47 |
| Request seconds (including failures) | 372.2 | 248.2 |
| Requests | 12 | 15 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 19.2 | 40.3 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 65.0%, vendor 29.4%, amount 61.5%, category 42.9%, note 100.0%

Repair rate per column, yours: date 70.0%, vendor 94.1%, amount 69.2%, category 92.9%, note 100.0%

### Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 15 |
| Errors | 0 | 0 |
| Prompt tokens | 17537 | 19908 |
| Completion tokens | 6439 | 4080 |
| Avg gateway latency (ms) | 30968 | 16495 |
| Cost | $0.00 | $0.00 |

### Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| junk | qwen2.5:3b | 1 | 3 | 6.9 | 0 | 0 |
| clean | qwen2.5:3b | 11 | 55 | 208.3 | 0 | 0 |
| category | qwen2.5:3b | 2 | 7 | 25.3 | 0 | 0 |
| vendor | qwen2.5:3b | 1 | 2 | 7.8 | 0 | 0 |
| note | qwen2.5:3b | 0 | 0 | 0.0 | 0 | 0 |

#### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| junk | 226 | 104 | 1.4% | 2.8% | ollama: 1 |
| clean | 18001 | 3437 | 89.4% | 83.9% | ollama: 11 |
| category | 1304 | 410 | 7.1% | 10.2% | ollama: 2 |
| vendor | 377 | 129 | 2.1% | 3.1% | ollama: 1 |
| note | 0 | 0 | 0.0% | 0.0% | n/a |

Most request time: **clean** (83.9%). Most tokens: **clean** (89.4%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

### Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11534`
- Prompt bytes: stock 1746, yours 5777
- Answer-key check: no dataset ids or golden rows found in prompts

### Reproduce

`TEAM=team.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `4dfac1d1a095`. Team file sha256 `a15ccd9150bc`, stock `13571dac3037`.

**Other seeds, same team, same machine** (every fight reruns the stock team, so each row is its own pair):

| seed | stock | route-on-values | delta |
|---|---|---|---|
| 777 | 60.0% | 90.6% | +30.6 |
| 12345 | 34.6% | 77.8% | +43.2 |
| 20261120 | 43.2% | 87.5% | +44.3 |
| 12345 | 24.7% | 82.7% | +58.0 |
| 12345 | 37.0% | 76.5% | +39.5 |
| 12345 (card above) | 37.0% | 77.8% | +40.8 |
| 1 (not used while tuning) | 67.1% | 86.3% | +19.2 |
| 42 (not used while tuning) | 57.8% | 80.4% | +22.6 |
| 2026 (not used while tuning) | 47.1% | 84.3% | +37.2 |
| 31337 (not used while tuning) | 66.7% | 89.7% | +23.0 |
| 99 (not used while tuning) | 64.9% | 77.7% | +12.8 |

The team beat stock in all eleven fights on eight seeds: worst delta +12.8 (seed 99), mean +33.7. The last five seeds were run after the team was frozen. The stock team moved by up to 17 points between runs of seed 12345 on this machine (24.7% to 42.0%), so read single fights with care.

## 2. Team

**Route on values, not on a model's opinion.** One model (`qwen2.5:3b`, 1.93 GB) and four routes that read the data itself.

1. **`junk-route` → `junk`.** Junk rows are exactly the rows with an empty id, so a route on `id` sends only those to a stage that marks them dropped. No model has to decide what junk looks like.
2. **`clean`** (batch 5). One pass with the generator's public vocabulary in the prompt: every vendor with its category, the category synonyms, the note values, the seven date formats and the fixed year. It also puts `"drop": true` on every row and lets plain code decide: the referee keeps one copy of each id and refuses drops of rows whose id appears once. That is why the card shows many refused drops and no real rows dropped.
3. **`category-route` → `category`, `vendor-route` → `vendor`, `note-route` → `note`.** After cleaning, a row whose value is still a *known messy form* (a category synonym or a blank; a vendor in upper, lower or swapped case; a note with quotes or double spaces) goes to a narrow specialist that fixes only that column. Rows already in canonical form skip every model. The route keys are generated from `fightnight/corrupt.py`; no golden rows, no dataset ids.

The kit's `triage-and-route.yml` lost because a 3B model's tag decided where rows went. Here nothing the model says decides the routing.

**What changed the result** (one change at a time; numbers are whole fights):

| change | machine · seed · rows | before → after |
|---|---|---|
| shipped `team.yml` vs stock | MacBook M5 · 795564 · 20 | lost by 10.0 points (one run) |
| knowledge-rich cleaner + two value routes (category, vendor) | MacBook M5 · 795564 · 20 | 47.5% → 87.5%; the category and vendor specialists received 2 rows and 1 row (the note route came later) |
| junk route + a separate raise-a-hand dedupe stage | MacBook M5 · 12345 · 50 | 46.9% → 79.0%; junk kept 3 → 0, duplicates kept 2 → 1 |
| no duplicate handling vs the separate dedupe stage | MacBook M5 · 20261120 · 50 | 52.3% with 7 duplicates kept vs 76.1% / 67.0% with 0 |
| drop flag folded into the cleaner vs the separate stage | DGX Spark · 777 and 12345 · 50 | 80.0% and 85.2% in 106 s and 112 s, vs 67.1% and 80.2% in 155 s each |
| final team vs no duplicate handling (video, part 4) | DGX Spark · 12345 · 50 | 72.8% → 77.8%, duplicates kept 2 → 0 |

What did not work: asking the model to *find* the repeated ids itself. On a 58-row file `qwen2.5:3b` flagged none of the 5 duplicates (it returned two rows, one of them a duplicate, without the drop flag).

## 3. Feedback (the friction log)

Specific beats polite.

**Where did setup or the fight slow you down or break?** Steps to reproduce if you can.

1. A copy made with "Use this template" does not pass `make check-card`. The template creates a new first commit, so the card's referee git is a commit that is not on mozilla-ai's main, and verify_card reports "referee commit b10bd86 is not on origin/main" even though fightnight/ is byte-identical. Repro: create a repo from the template, `make fight` (ROWS=50), then in a fresh clone of mozilla-ai/otari-fight-night run `make check-card CARD=<that fight-card.json>` → FAIL. Workaround: rebase onto upstream main so the last commit touching fightnight/ is upstream's; then it passes.
2. The same seed does not give the same score: stock went 57.5% → 47.5% on SEED=795564 ROWS=20, and 34.1% → 42.0% on SEED=20261120 ROWS=50. One fight per change is not enough to tell a better team from noise.
3. With the machine busy, one 58-row request hit the 120 s TIMEOUT_SECONDS (ReadTimeout). The rows were left as they were with a one-line warning — the right call, but easy to miss.
4. Docker Desktop was not running; starting it asked for an admin password for "privileged port mapping" and the daemon still did not come up until `docker desktop restart` (about 8 minutes). Not Otari's fault, but the README could say "check `docker info` first".
5. On an NVIDIA DGX Spark (aarch64 Linux) the card's Machine section prints `CPU:` empty and `GPU: NVIDIA GB10 ([N/A])` — nvidia-smi returns N/A for memory on that unified-memory machine.

**What did you look for in Otari (dashboard, logs, config) and not find?**

The model's reply text. When a stage's rows came back "lost or garbled", I wanted to see what the model actually said. fight-log.jsonl has rows, seconds and tokens but no text; Otari's traces API keeps every request (/api/v1/organizations/me/traces) but `content` is {} and `content_access` is "none"; `docker compose logs otari` has one access-log line per request. I could not find a setting in otari.yml to turn content capture on, so I re-sent the same messages to Ollama by hand to debug.

**Would you put Otari in front of your own local models after this? Why or why not?**

Local models: demand for running models locally, on machines like the DGX Spark, has been growing lately.

## 4. Video

Link to your screen recording, up to 3 minutes, with your voice: `make fight` running, your fight
card, and what you changed in `team.yml` and why.

**[otari-demo-final.mp4](https://github.com/woorichicken/otari-route-on-values/releases/download/v1.0/otari-demo-final.mp4)** (2:19, 1920×1080, my own voice).

The terminal is a real asciinema recording of the scored fight on the DGX Spark (`SEED=12345 PRESET=medium ROWS=50`), played back as recorded. Waits over 1 s are shortened, and the panel on the right repeats numbers from that recording.

Parts: `team.yml` (0:00) · `make fight` (0:26) · fight card (1:26) · before and after the drop flag (1:53).
