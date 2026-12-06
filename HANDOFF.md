# Handoff: hackathons, Side-Eye Swarm, and the next project (personal website)

Read this first. It catches you up on a long conversation so you can keep helping without re-asking.

## Who the user is
- High school senior in Philadelphia (he/him). Interested in quant, ML and building things.
- Won an **Honorable Mention (+$1,500 scholarship)** at the Veritas AI International High School Hackathon (1,000+ projects) with **Recess Ready**: tells Philly school staff the night before whether recess is safe (Open-Meteo weather data, random forests, Gradio, honest testing). It missed the finals because **the ML lost to a simple baseline**.
- Python is still developing: he's working through Kaggle Learn Python (functions, booleans and conditionals). He's learned HTML, Canvas and JavaScript basics by building Side-Eye Swarm.
- Common mistakes: misspelled names and capitals (`fillStiyle`, `lavel`, `numHANDS`), missing commas and braces, and typing code into the terminal instead of the editor. **Check spelling first when debugging.**
- Uses a Mac. Default browser is Safari or DuckDuckGo, and **Chrome works best** for webcam and AI projects.

## How he wants to be helped
- **One recommended option** at each decision, not five.
- **Small steps.** Explain code in plain English, then **quiz** him.
- He often asks for the **whole fixed file**. That's fine, but say what changed and why.
- Every number in a README or demo must come from running the code. Free, public data only, no personal data.
- Casual tone, short messages. He types fast with typos.
- **Never paste his API keys anywhere.** He has shared his Hackatime key in chat many times; remind him to reset it.

## Hackathon 1: Cosmo Hacks 2026 (Devpost, Middle/High School division)
Rules were read directly from https://cosmohacks.devpost.com/ and its rules page:
- **Build window: Dec 19, 2026, 10:00 AM CST → Jan 18, 2027, 4:00 PM CST.** All project code must be written in the window; don't create the project repo before Dec 19.
- One theme: **"Tech for Student & Community Life."** Teams of up to 4.
- Required: a public GitHub repo and a **2–3 min video that states "Middle/High School division" at the start** (or no prizes). AI is allowed but must be disclosed.
- Score: creativity, functionality, technical, impact + theme, presentation, 20 points each. **+3 bonus points per workshop attended live** (7 workshops: Dec 19–20 and Jan 18). Everyone must join Discord and set division and country on Devpost.
- **Team of 4:** him (lead coder: model and evaluation), a second coder, and two non-coders split into a "Story lead" and an "Ops lead."
- **Top idea: "Closure Alarm"** (acquitted 6–0 in a mock-jury "court" trial). Shows the public warning signs that came before past college closures. Data: FSA closed-school records, Heightened Cash Monitoring lists (baseline), financial responsibility scores, IPEDS. LightGBM with calibration; time split plus held-out states; banner "risk signals, not a prediction." **Before Dec 19:** count closures by year (go/switch cutoff), confirm the sources share a school ID, and define merger vs. closure. Backup idea: Debt Check v2 (use a neighboring-state or national baseline, not same-state, with held-out states).

## Hackathon 2: Hack Club Phantom
- https://phantom.hackclub.com/: a 3-day escape-room hackathon in Philadelphia. **50 approved Hackatime hours** earn an invite (or shop prizes). Time is tracked by Hackatime and reviewed. Pasted code counts for little.
- He needs **Hack Club identity verification** before shipping. His personal goal is 250 hours.
- Fragment expiry and the exact age rules weren't confirmed; he should ask in the Hack Club Slack Phantom channel.

## Project: Side-Eye Swarm — DONE (for now)
- Repo: https://github.com/Brandozerd/side-eye-swarm (public). **Demo:** https://brandozerd.github.io/side-eye-swarm/handswarm.html (GitHub Pages was just turned on; a `.nojekyll` file is in the repo).
- Hackatime showed about 8 hours at last check.
- Files:
  - `handswarm.html` is the main app: split screen, swarm with 3,000 particles, MediaPipe hand tracking, smoothing, grace period and pinch hysteresis. Modes on keys 1–5 (cloud, condensed, word, hand mirror, ASL); L cycles layouts. Gestures: pinch, fist, palm, thumbs-up to change mode, point to transfer particles between hands. Pinch explodes the hands in mirror mode.
  - `hands.html` is the hand-tracking test lab.
  - `asl.html` records ASL fingerspelling and classifies it with kNN; its data in localStorage is shared with `handswarm.html`.
  - `index.html` is the original mouse-only swarm.
- The README is written in a casual voice (he got permission to use AI for it; it includes an AI disclosure). Claude wrote large parts of the later features, and that's disclosed.
- Ideas not done (optional later): eye tracking (WebGazer), a 3D hologram (Three.js plus head tracking), and an honest ASL accuracy test on other people's hands.

## NEW PROJECT: a personal "about me" website
He's now making a webpage about himself. Things worth knowing:
- This repo (`Brandozerd/Brandon-Profile-`) may be where it lives. Check the existing code first; GitHub lists it as TypeScript.
- Good content to feature: Recess Ready (Veritas Honorable Mention), Side-Eye Swarm (link the live demo), Cosmo Hacks (upcoming), and interest in quant and ML.
- **Privacy:** ask before putting his email, location or social links on a public page. Don't add them by default.
- Phantom reviewers dislike AI-written READMEs and copy. Let him write his own bio text; help with structure, design and code.
- Host it on GitHub Pages (`.nojekyll` for plain HTML) so the link works without installs.
- For git: edit in one place only (codespace OR github.com) to avoid the rejected-push and merge issues he hit.
