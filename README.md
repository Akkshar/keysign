# KeySign

KeySign recognises who is typing from the rhythm of their keystrokes. It notices when
somebody else takes over the keyboard, and it runs on your own machine.

Built with Claude Code for a 48-hour GDG hackathon at VIT Vellore in September 2026.

## Results

Measured on our own recordings: four enrolled people and one known non-user, all on one
laptop. They say nothing about the general population.

| What | Result |
|---|---|
| Telling five typists apart from 10 seconds of typing | 94.4% on recordings kept out of training (chance is 20%) |
| Noticing that a new person has taken the keyboard | 6 to 9 seconds |
| Face check, used as a second factor | owner scored 0.42 to 0.87, other people 0.11 to 0.25, over 58 frames |

`pipeline.identity eval` prints 95.6%. That run lets windows from one recording fall on
both sides of the train/test split, so the figure above, which keeps each recording whole,
is the fairer one.

## How it works

    keystrokes -> timing features -> personal baseline -> four checks -> dashboard

A 10-second window is scored every 500 ms on 28 features, such as how long keys are held,
the gaps between them, pauses and corrections.

- **Identity**: a random forest names the typist, or says "unknown" when it isn't sure.
- **Threat**: raises a silent alert when typing moves far from the owner's baseline. A
  webcam check then helps tell an intruder from an owner under pressure. The camera never
  locks the machine by itself.
- **State**: estimates mental load with a fixed rule. A trained model scored only 0.66 AUC
  on people it hadn't seen, so it is switched off. This is the weakest of the live checks.
- **Drift**: a chart of public long-term typing data. It scores nobody and diagnoses
  nothing.

## Run it

You need [uv](https://docs.astral.sh/uv/) and Node.

```bash
npm --prefix ui install && npm --prefix ui run build
uv run python -m agent --setup     # reports what is missing and fetches the face models
uv run python -m agent
```

A fresh clone has no profiles, so the app opens on calibration: ten sentences, about two
minutes. Everything after that is measured against your own baseline.
[docs/setup.md](docs/setup.md) covers the full path, including phone alerts.

The agent runs the backend, a keyboard hook, a tray icon and the dashboard window. Useful
flags are `--no-window`, `--no-capture`, `--browser` and `--port`.

## Privacy

- Scoring happens on the machine. The network is used only to fetch the face models during
  setup, and for three optional features that are off until you configure them: phone
  alerts, Firebase sign-in and Gemini explanations of the State score.
- The desktop agent saves key timings and a key class (letter, digit, space, edit,
  modifier), not the key itself. It pauses while a password manager or sign-in window is in
  front.
- `data/` holds people's typing, baselines and face frames, and is ignored by git.

To move a profile to another machine:

    uv run python -m backend.profile_io export "Your Name" -o you.keysign
    uv run python -m backend.profile_io show you.keysign      # writes nothing
    uv run python -m backend.profile_io import you.keysign

## Development

    uv sync
    uv run python -m pytest -q

To record samples in the browser, run `node capture/serve.js` and open
http://localhost:8080. Export the JSON into `data/samples/`, then build features with
`uv run python -m pipeline.features data/samples/<export>.json -o data/features.csv`.

| Folder | Contents |
|---|---|
| `capture/` | Browser page that records typing samples |
| `pipeline/` | Feature extraction, baselines and models ([notes](pipeline/README.md)) |
| `backend/` | FastAPI and WebSocket server, checks and alerts ([notes](backend/README.md)) |
| `agent/` | Desktop app: keyboard hook, tray icon and window |
| `ui/` | Main dashboard, with design credits ([notes](ui/README.md)) |
| `dashboard/` | Small fallback dashboard |
| `docs/` | [Setup](docs/setup.md), [data format](docs/data-format.md), [demo runbook](docs/demo-runbook.md), [pitch and measured numbers](docs/pitch.md) |
