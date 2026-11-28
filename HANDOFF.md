# Handoff: Hackathon prep for a Philadelphia high schooler

Read this first. It catches you up on a long conversation so you can keep helping without re-asking.

## Who the user is
- High school student in Philadelphia, **Middle/High School division** (ages 13–18). Male. Use they/them if unsure.
- Won an **Honorable Mention (+$1,500 scholarship)** at the Veritas AI International High School Hackathon (1,000+ projects) with **Recess Ready**: tells Philly school staff the night before if recess is safe (Open-Meteo weather, random forests, Gradio, honest testing). Missed finals because the **ML lost to a simple baseline** (the weather forecast).
- Knows some Python, pandas, scikit-learn, Gradio; uses AI tools a lot. **Weak Python fundamentals**: currently doing Kaggle Learn Python (functions, booleans/conditionals). Often confuses the **editor vs. the terminal** (types Python into bash).
- **Team of 4 for Cosmo Hacks:** the user (lead coder: model + evaluation), one other coder (data + app), an ideas person, a production person. The two non-coders overlap; split them as a "Story lead" (problem, interviews, script, voiceover) and an "Ops lead" (workshops, Devpost page, number-checking, video edit, submit).

## How the user wants to be helped
- **One recommended option** at each decision, not five.
- **Small steps.** Explain every piece of code in plain English, then **quiz** them. They must be able to explain everything to judges.
- **Every number** in a README, demo or video must come from actually running code.
- **Free, public data only.** No paid APIs, no personal data.
- Tell them when to commit to git.
- Casual tone; short messages; they type fast with typos.

## Hackathon 1: Cosmo Hacks 2026 (main target)
Rules were read directly from https://cosmohacks.devpost.com/ and /rules:
- **Build window: Dec 19, 2026, 10:00 AM CST → Jan 18, 2027, 4:00 PM CST** (5 PM Philly time). **All project code must be written in the window.** Practice and planning before is fine. **Do not create the project repo before Dec 19.**
- One theme, no tracks: **"Tech for Student & Community Life."** Divisions are judged separately.
- Teams up to 4, all in the same division.
- Required: **public GitHub repo** and a **2–3 minute demo video** that **states the division at the start** ("Middle/High School division"); without it they're **ineligible for prizes**. The Devpost page must cover the problem, what it does, tools, and the team.
- **AI allowed; disclose how it was used.**
- Scoring: creativity, functionality, technical implementation, impact + theme, presentation, **20 points each**. **+3 bonus points per workshop attended live**, up to 7 workshops (Dec 19: Momen noon, Formaloo 2 PM, ProtoFlow 6 PM; Dec 20: Defold 10:30 AM, Building with AI 4 PM, Doriax 6 PM; Jan 18: Thunderstrike 10:30 AM; all CST). Attendance forms due Jan 18, 4 PM CST.
- Everyone must join Discord and set division + country in Devpost registration.
- Plan: **submit Jan 15**, Jan 16–18 buffer.

### Idea selection (done with the `court` skill: mock jury trials)
Target users: **college students**, close to **mental health but not therapy** (user said counseling already exists).
- **Convicted:** Stay or Go, Rent Shock, Walk Home, Leave-By, Net Price Surprise, Quiet Nights v1, Debt Check v1.
- **Acquitted:**
  - **Closure Alarm (6–0)** ← current top pick. A web app that shows the public warning signs that came before past college closures. Data (unverified): Federal Student Aid closed-school records (outcome), Heightened Cash Monitoring lists (baseline), financial responsibility scores, IPEDS. LightGBM with calibrated probabilities; baselines: watch list alone + a "small and shrinking" rule; time split + held-out states. Fallback: an aggregator of official warning signs. Banner: "risk signals, not a prediction." Jury conditions: count closures by year **before Dec 19** with a fixed go/switch cutoff; never show a bare score or "will close"; consider a softer name; confirm the sources share a school ID; define how mergers differ from closures.
  - **Debt Check v2 (6–0):** debt/earnings by major at a school, with labeled estimates for suppressed programs. **Known flaw:** the same-state median baseline can't run when whole states are held out; use a neighboring-state or national baseline instead.
  - **Quiet Nights v2 (4–2):** reported 311 noise complaints around campus calendar events.
- Trial records were in a temporary scratchpad and may be gone.
- **Dataset checks still pending:** this session's network could only reach cosmohacks.devpost.com, so **no datasets were verified**. The ideas person should check them in a browser.

### Prep plan
A 2-week sprint (Nov 22 – Dec 5), Python fundamentals first, then: honest evaluation (time and group splits, baselines that work on held-out groups), LightGBM, calibration, joining messy data, Streamlit deploy, git. Practice repo: **`Brandozerd/prep-practice`** (has `test.py`).

## Hackathon 2: Hack Club Phantom (active now)
- https://phantom.hackclub.com/: a **3-day escape-room hackathon in Philadelphia**. Earn an invite with **50 approved hours** of building creative projects (tracked by **Hackatime**; time before Aug 6, 2026 doesn't count). Hours can also be spent in a prize shop.
- Each person earns their own hours (likely; team rules unconfirmed).
- User needs **Hack Club identity verification** before shipping (in progress; may need a parent). They can build before verifying.
- **Project: "Side-Eye Swarm 😒"** (Phantom project #6269, a draft). Hundreds of glowing bots in the browser, controlled by **eye tracking via webcam** (WebGazer.js for gaze, MediaPipe Face Mesh for blinks), inspired by Big Hero 6's microbots (original, not a copy). Draw a shape with your eyes, blink to finish, and the swarm builds it. Accessibility angle: people who can't use their hands. **Nothing to buy**; webcam only.
  - Repo: **`Brandozerd/side-eye-swarm`**. Has `.devcontainer/devcontainer.json` (auto-installs the WakaTime extension; writes the config from a `WAKATIME_API_KEY` Codespaces secret that **is not set up correctly yet**) and `index.html`.
  - **Done:** Step 1 (500 drifting bots) and Step 2 (bots follow the mouse with trails), plain HTML canvas + JS. Run with `python -m http.server 8000`, then the Ports tab → globe icon.
  - **Next:** text/shape targets → separation → WebGazer gaze + calibration + smoothing → blink controls → GitHub Pages → README.
  - Phantom form notes: AI declaration must be **honest** (they use Claude as a tutor). Demo URL later: `https://brandozerd.github.io/side-eye-swarm/`.
- **Hackatime status: uncertain.** The key was written directly into `~/.wakatime.cfg` in the codespace. Check with `grep -c "api_key = ." ~/.wakatime.cfg` (expect 1) and `~/.wakatime/wakatime-cli* --today`. **The user has pasted their API key into chat many times; keep urging them to reset it in Hackatime Settings and never paste it.** Do not copy the key into any file or message.

## Other hackathons researched
- **Nearby, in person, for high schoolers:** Philly Codefest High School Edition (Drexel; a Feb 28, 2026 edition happened, watch for 2027), HackWCU (West Chester), MetroHacks (Boston), TeenHacks LI (NYIT), MamoHacks (Westchester, May), BevHacks (Brearley, NYC).
- **Travel or lodging help:** Hack Canada (Jan 8–10, 2027, U of T; high school or university; partial travel reimbursement; apply by Dec 31; sleeping at the venue unconfirmed; **clashes with Cosmo Hacks**). Hack Club Expedition (Bergen, Norway boat hackathon, April 2027, 100 hours for a spot; flights **not confirmed** covered). Molten (Reykjavík, Feb 2027). Hack Club Sleepover (Chicago, late April; **may be girls/gender-diverse only**, user is a boy, so likely ineligible).
- **Correction made:** MIT Blueprint's official archives say **no travel or lodging reimbursement**.
- Best ongoing source: https://hackathons.hackclub.com/

## Open to-dos for the user
1. Reset the Hackatime API key; set the `WAKATIME_API_KEY` Codespaces secret properly; confirm time is tracking; link `side-eye-swarm` in Phantom.
2. Finish Hack Club verification.
3. Continue Side-Eye Swarm (Step 3 onward).
4. Before Dec 19: the ideas person counts college closures in FSA records (the Closure Alarm go/switch check); team registers on Devpost, joins Discord, assigns workshops.
5. Keep doing Kaggle Learn Python.
