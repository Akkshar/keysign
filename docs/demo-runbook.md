# KeySign demo runbook

One laptop, one phone, three teammates at the table, three minutes.
Print this or keep it open on a phone. Everything runs on the laptop; the
only thing that leaves it is the silent alert to the phone.

## Cast

| Role | Who | Why |
|------|-----|-----|
| Typist A (owner of the session) | Akkshar | 25-sample baseline, cleanest identity (96-99%) |
| Typist B (takes the chair) | the second enrolled person | furthest from A's baseline (4σ), strongest stress signal |
| The interrupter | anyone else | stands behind A, counts down, talks over them |
| Narrator | whoever is not typing | reads the beats below |

Phone: the one with the ntfy app subscribed to the topic. Volume on.

## Start-up, the short way (use this)

One command. It starts the backend, hooks the keyboard for every application,
puts a tray icon up and opens the app window with no address bar:

    cd "C:\Users\akksh\OneDrive\Desktop\C2C"
    uv run python -m agent

Stop it from the tray, or with `uv run python -m agent --quit`. After any
`npm --prefix ui run build`, restart it (or tray -> Reload the dashboard): the
window keeps its own cache and will otherwise show the older build.

**Signing in.** The window remembers whoever signed in last on this machine, so
usually there is nothing to do. If it asks:

- *Continue with Google in your browser* opens Chrome (this machine's default is
  Arc, which does not hold the Google session). Sign in there and the window
  picks it up on its own in a second or two; the browser window then says it can
  be closed.
- Or type an email and password straight into the window. No browser, no pop-ups,
  and creating an account works the same way.
- Or *Continue as operator*, which skips sign-in and picks the profile from a
  dropdown. Fastest path if anything misbehaves.

**A reviewer who wants their own profile.** They sign in, and because that account
has no profile they are offered one: ten sentences, five typed normally and five
at speed, about two minutes. At the end the machine measures against them, and
the numbers on that screen are the ones it just measured. Alerts are held off
while anyone is at a sign-in screen or calibrating, so nothing locks the laptop
in a reviewer's face.

Two things to know about that:

- it points the machine at the reviewer. To go back to Akkshar for the chair
  swap, use the profile dropdown in the header;
- it retrains the identity model in the background, about twenty seconds. If the
  retrained model turns out worse on held-out samples, the previous one is put
  back and Settings says so, so a calibration cannot spoil the swap demo.

## The long way (three terminals, only if the app will not start)

    cd "C:\Users\akksh\OneDrive\Desktop\C2C"

Terminal 1, capture page:

    node capture/serve.js

Terminal 2, backend (no auto-reload during the demo):

    uv run python -m backend --no-reload

Terminal 3, dashboard (the team UI):

    npm --prefix ui run dev

Open two Chrome windows side by side, or one on the projector and one on
the laptop screen:

- http://localhost:5173 — the dashboard (team UI). This goes on the projector.
  Fallback: `npm --prefix dashboard run dev` gives the minimal dashboard on http://localhost:5175.
- http://localhost:8080 — the capture page. This stays on the laptop.

On the capture page: User = `Akkshar Ranjan`, tick **Live**. The status
should read `streaming · session …`. On the dashboard, the header pill should
read **Live · on-device backend** and the user selector should show
`Akkshar Ranjan · 25 samples`. Typing directly into the dashboard also
streams to the backend, so either window can be the typing surface.

## Pre-flight checklist (2 minutes)

- [ ] http://localhost:8000/ shows `"alerts": "ntfy"` (topic picked up). If it
      says `log-only`, the env var isn't set in that terminal: close it, open a
      new one, start the backend again.
- [ ] http://localhost:8000/api/alerts shows `"channel":"ntfy"` (the team UI has no channel tag; the lite dashboard does).
- [ ] A types one sentence: distance settles near 1σ, Identity shows
      Akkshar Ranjan, State shows deep focus / engaged.
- [ ] Phone test: `curl -d "KeySign check" https://ntfy.sh/<topic>` buzzes.
- [ ] Replay file loaded on the capture page (Replay row → choose
      `data/samples/all_new_page.json`). This is the fallback.
- [ ] Wifi off test done once earlier: everything but the phone push still works.
- [ ] Laptop on power, notifications muted, screen lock off.
- [ ] `uv run python ui/tests/e2e.py` says ALL STEPS PASSED (it needs the
      terminal's `KEYSIGN_NTFY_TOPIC` unset and no backend already running).
- [ ] After any `npm --prefix ui run build`, restart the agent (or tray ->
      Reload the dashboard). The app window has its own HTTP cache and used to
      keep showing an older build.
- [ ] The header names the right person under "measured against". A calibration
      run points it at whoever calibrated.
- [ ] Face models present: `uv run python -m backend.faces fetch` says
      `engine now: sface`. Owner enrolled in Settings (facing the screen,
      glancing sideways, looking down at the keys) from BOTH cameras.
- [ ] `data/settings.json`: `toast_on_alert` on if the tray notification is
      part of the story, off if the projector must stay clean.

## The three minutes

**0:00 — Hook (narrator, 20 s).** "Everyone's typing has a rhythm as
personal as a signature. KeySign listens to that rhythm, builds a private
baseline, and answers four questions from one signal: who is typing, what
state they're in, whether something is wrong right now, and whether their
baseline is drifting. Nothing leaves this laptop."

**0:20 — Beat 1, calm (A types, 30 s).** A types the prompt on the capture
page at a normal pace. Point at the dashboard:

- Identity view: `Akkshar Ranjan`, confidence 90%+, "~1σ from Akkshar Ranjan's calm baseline".
- State view: cognitive load low, focus high, interruption shield on.
- Threats view: ALL CLEAR, Level 0.

Say: "This is Akkshar's normal. One sigma means: exactly like the 25 calm
samples he recorded. The system already knows it's him." (Keep the Identity
view up for beats 1 and 3, State view for beat 2, Threats view when the alert
lands; the sidebar switches instantly.)

**0:50 — Beat 2, load (interrupter + A, 40 s).** Interrupter stands
behind A, starts a loud 20-second countdown and talks over them; A keeps
typing as fast as possible. Watch State climb toward high load and the
drivers change to `speed_kps +`, `error_rate +`, `rp_negative_ratio +`.

Say: "Same person, different state. Faster, sloppier, keys overlapping.
Other apps can ask `/api/state` and get one word back: defer. This is what
'do not disturb' should have been."

If the State meter stays under 50: A is too calm. Interrupter gets louder,
A types with both hands faster than comfortable. It lifts within 5 seconds.

**1:30 — Beat 3, chair swap (B, 30 s).** Mid-sentence, B slides in and
keeps typing the same prompt. Don't touch the user field. Within about
two seconds:

- Identity flips to `Typist B` (or UNKNOWN USER if B is stressed), 3-4σ.
- Threats view: Caution at once, then **Alert · intruder** after about six
  windows (~3 s) of identity naming B while the declared user is still A
  (the first seconds of any session never count, so B must keep typing).
- **B must keep typing steadily, and this is why.** Identity is only as good as
  the window is full: measured across every recording on this laptop, a window
  with 20-29 keys gives the classifier a median confidence of 0.79 and the head
  calls it "unknown" 58% of the time, while one with 50-69 keys gives 0.98 and
  16%. Hunt-and-peck through the swap and the alert still fires on distance, but
  it names nobody. A steady sentence is what makes it say "Typist B" out loud.
  The alert now waits a moment for that name (median 2 s, backend/actions.
  settle_identity), so a couple of seconds of continuous typing after the swap
  is what puts a name on the phone.
  Then, if "Photo on intruder alert" is on: the camera opens for one frame,
  the backend checks it against A's enrolled face, and B's face plus a
  screen snapshot go to the phone because it is not A. The Threats log
  shows the thumbnail, the verdict and the distance;
  the duress modal pops on the dashboard (dismiss it, it's the operator's view).
- The phone buzzes: "KeySign: possible intruder". Hold it up.

Say: "The declared user is still Akkshar. The keyboard says otherwise. The
alert is silent on the screen: the person at the keyboard sees nothing.
That's the duress case too, when it IS you, typing under pressure."

**2:00 — Beat 4, drift (narrator, 30 s).** The real drift chart lives on the
lite dashboard: have http://localhost:5175 open in a second tab (start it with
`npm --prefix dashboard run dev`), scroll to the Drift panel, pick `mt_U`. The
team UI's Drift view is illustrative only.

Say: "Fourth question: is the baseline moving over months? We don't have
years of our own data yet, so this is public data: 22 people, 15,000
typing tests. This one drifted three sigma over two years. On the CMU
benchmark, an identity model trained on early sessions loses a third of
its accuracy on later ones. Baselines move. That's the roadmap: a
screening signal, never a diagnosis."

**2:30 — Close (30 s).** Back to the top of the dashboard.

Say: "One pipeline, four heads. Identity 98% on our team. State and Threat
running live, alert on a phone. Drift as the vision. Every keystroke stayed
on this laptop. Questions."

## Numbers slide (say them, don't read them)

Re-measured 2026-09-08. The three struck-through rows were wrong and are kept here
so nobody quotes them from memory; `docs/pitch.md` carries the full checked table.

| Claim | Number |
|-------|--------|
| Identity, cross-validated, live-shaped windows | 95.6% on 2074 windows, 5 classes (chance 20%) |
| ~~Identity~~ | ~~97.7%~~ — that was whole enrolment samples, not what the demo runs |
| Own-baseline distance vs other-person distance | 0.8-1.6σ vs 1.8-4.1σ |
| Face check: called the owner / called somebody else | 0.42-0.87 vs 0.11-0.25, no overlap on 58 real frames |
| Camera as the second factor | 104 alerts with a verdict: 39 kept local, 23 downgraded, 42 locked |
| ~~Stress detection AUC~~ | ~~0.97~~ — the model scores 0.66 and is gated off; the live head uses the rule |
| Public benchmark scale | CMU 51 people, 20,400 samples |
| Longitudinal data behind Drift | 22 people, 15,003 tests, up to 3 years |
| Datasets converted into one format | 4 public + ours |
| Timing resolution | 0.1 ms |
| Tests | 135, plus a 13-step end-to-end |
| ~~Tests~~ | ~~60~~ |

## If something breaks

**The alert fires but nothing reaches the phone.** Check `KEYSIGN_NTFY_TOPIC` is
set in the terminal that started the agent. The alert is logged either way, and
Threats -> Silent alerts shows what the machine decided and why.

**A swap is detected but nothing happens.** That was a bug: the handover counted
alerts, and the count resets after a six-second pause (fixed 2026-09-07). If it
ever returns, the giveaway is a row in `data/alerts.jsonl` with no verdict JSON
beside it in `data/alert_photos/`.

**Google sign-in will not finish.** Use email and password in the window, or
Continue as operator. Neither needs a browser.

**The camera light keeps coming on.** Someone is typing at a sign-in screen while
the machine still measures against the last person. It is held off now; if it
happens anyway, Settings -> Webcam burst switches it off for the demo.

## If something breaks (the older notes)

| Symptom | Fix |
|---------|-----|
| Dashboard pill says "No backend on :8000" | Terminal 2 died. Restart `uv run python -m backend --no-reload`; the dashboard reconnects on its own. |
| Capture page status "disconnected" | Untick and re-tick **Live**. |
| Nothing moves when typing | Cursor isn't in the textarea, or Live is off. Click into the box. |
| Stranger is called a teammate | The distance rule passes people whose timing sits inside that teammate's calm spread. Fix after the demo: `uv run python -m backend.sessions export` their recording as `Stranger N`, merge into `data/samples/strangers.json`, rebuild windows, retrain. |
| Identity says UNKNOWN for A | A is typing far from calm (nervous). Take a breath, type one slow sentence; it settles in 5 s. Or say "and that's the open-set rule working" and move on. |
| Threat never reaches ALERT | Intruder: 6 windows (~3 s) of identity disagreeing with the declared user, with 25+ keys in the 10 s window. Keep typing; do not press Reset mid-swap (it restarts the clock). Duress (same person): 6 windows over 3σ. |
| Alert arrived, no photo on the phone | Settings: "Photo on intruder alert" must be On and the owner enrolled ("Enrol my face"). If the log says "matched owner", the person in frame scored under the owner's threshold: enrol five more frames in this lighting. Photos are always kept in data/alert_photos. |
| A teammate shows as UNKNOWN USER | Their live typing is under the 85% confidence bar. Ten calm samples from them on this laptop, then `uv run python -m pipeline.rebuild` (snapshots first). |
| Phone silent | Wifi. Say "the alert is in the local log" and open http://localhost:8000/api/alerts. |
| Anything else | Replay. Capture page → Replay row → pick a sample → Replay. It streams a real recording at its original pace: `Typist B · stress` for the chair swap, `Akkshar Ranjan · calm` to reset. |

## Reset between rehearsals

Click **Reset** on the capture page's Live row (clears the backend window),
wait one minute before expecting another phone push (cooldown), and put
the user field back to `Akkshar Ranjan`.

## Do not

- Don't type in the User field during the demo; the swap works because it stays on Akkshar.
- Don't paste the topic name on a slide.
- Don't let anyone "just try it" on the demo laptop between rehearsal and stage: every stray sample changes nothing, but a stray Clear-all on the capture page deletes the localStorage session (the JSON files are safe).
