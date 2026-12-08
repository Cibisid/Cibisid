<a href="https://cibisid.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" width="100%" alt="Cibi Siddarth. Software engineer building reliable AI systems.">
  </picture>
</a>

<p align="center">
  <a href="https://cibisid.github.io"><b>Portfolio and live demos</b></a>
  &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/cibi-siddarth">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="mailto:cibi.siddarth@icloud.com">cibi.siddarth@icloud.com</a>
  &nbsp;·&nbsp;
  Jacksonville, FL
</p>

I build the unglamorous half of AI: the gates, gateways and evals that decide whether a model change is allowed anywhere near real users. Most of my work is making a system admit what it doesn't know, and then proving it in CI.

M.S. Computer Science (Data Science), University of North Florida · previously Software Engineer at Goldman Sachs · AWS Certified Machine Learning Engineer – Associate · open to AI/ML and backend engineering roles.

## Shipped

**[Gauntlet](https://github.com/Cibisid/gauntlet)** &nbsp;[![CI](https://github.com/Cibisid/gauntlet/actions/workflows/ci.yml/badge.svg)](https://github.com/Cibisid/gauntlet/actions/workflows/ci.yml)<br>
Treats prompts, models and guardrails like code. A change has to pass an offline gate for quality, security and cost, then survive a canary rollout that rolls itself back if live numbers slip.<br>
<sub>129 tests at ~98% coverage · proxy adds ≤ 1 ms for 99.7% of requests · canary 1 → 10 → 50 → 100%</sub>

**[LLM Gateway](https://github.com/Cibisid/llm-gateway)** &nbsp;[![CI](https://github.com/Cibisid/llm-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/Cibisid/llm-gateway/actions/workflows/ci.yml)<br>
One OpenAI-compatible connection to many AI providers, so an app keeps answering when one of them goes down. It prices every request, gives agents a shared MCP toolbox over live public data, and grades its own answers in CI.<br>
<sub>167 tests · 23/23 evals against a live model · <a href="https://cibisid.github.io/#demo-gateway">try the live demo</a></sub>

**[TrialBridge](https://github.com/Cibisid/trialbridge)**<br>
A clinician pastes a patient note and gets back the clinical trials that patient may qualify for, each with a plain-English reason. When the note doesn't say, it answers UNKNOWN instead of guessing.<br>
<sub>2,344 trials from ClinicalTrials.gov · 103,509 source files parsed · pgvector search plus a deterministic rules engine</sub>

**[Recovery Lab](https://github.com/Cibisid/recovery-lab-ios)**<br>
An iPhone app that keeps a heart-rate band connected in the background and logs every minute of the day. Built without a Mac: every push compiles the app on a GitHub runner.<br>
<sub>Swift · CoreBluetooth · unit-tested packet parser · no account, no analytics</sub>

## Pick your path

<details>
<summary><b>I'm a recruiter and I have 30 seconds</b></summary>
<br>

- **What I do:** backend and AI engineering in Python. LLM evaluation, RAG, agents, and the infrastructure around them.
- **Proof it works:** the three projects above run their tests and evals in public CI. Click a badge.
- **Background:** M.S. Computer Science (Data Science), UNF, 2026. Software Engineer at Goldman Sachs, 2022–2024. AWS Certified Machine Learning Engineer – Associate.
- **Also:** runner-up, 2025 AI for Good Hackathon (State of Florida), modelling housing affordability.
- **Next step:** [portfolio with working demos](https://cibisid.github.io) or [LinkedIn](https://linkedin.com/in/cibi-siddarth).

</details>

<details>
<summary><b>I'm an engineer and I want receipts</b></summary>
<br>

- [`llm-gateway/app/router.py`](https://github.com/Cibisid/llm-gateway/blob/HEAD/app/router.py): alias → candidates → rank → try → fall back. Never imports a vendor SDK, never branches on a provider name.
- [`llm-gateway/eval/runner.py`](https://github.com/Cibisid/llm-gateway/blob/HEAD/eval/runner.py): the golden set and its scoring. Skips report as SKIP, never PASS, and the judge fails closed.
- [`llm-gateway/docs/design-decisions.md`](https://github.com/Cibisid/llm-gateway/blob/HEAD/docs/design-decisions.md): why there is no agent framework, and what would change my mind.
- [Gauntlet's README](https://github.com/Cibisid/gauntlet#readme): the gate's statistics, the real-model results, and a "known gaps" section I'd rather you read from me than find yourself.

Every README here has a "what is not verified" section. That is on purpose.

</details>

<details>
<summary><b>I'm just here for the bugs</b></summary>
<br>

All real, all caught by evals after the unit tests were green.

- **The judge that didn't believe the calendar.** My LLM judge failed a correct answer for "using a future date". It was, in fact, that date. The judge had worked out today's date from its training data. The fix was to tell it what day it is.
- **"Do not restart."** A search for *how do I restart a pump* matched the manual section that says *Do not restart*, because "do" looked like a rare and meaningful word.
- **40 out of 40, then 0 out of 20.** My prompt-injection detector caught every attack it had seen before and none of the ones it hadn't. It is now a monitored signal, not a gate, and the README says so.
- **Cheaper, also worse.** A smaller model cost 55% less per case and dropped exact match from 99.6% to 95.6%. The gate said no. That exchange is the banner at the top of this page.

</details>

## Toolbox

**Daily** &nbsp;Python · FastAPI · PostgreSQL + pgvector · Docker · GitHub Actions<br>
**AI** &nbsp;LLM evaluation · RAG · MCP · agent orchestration · guardrails<br>
**Infra** &nbsp;AWS · Terraform · Kubernetes · Prometheus + Grafana<br>
**Also** &nbsp;SQL · TypeScript · Java · Swift

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Cibisid/Cibisid/output/snake-dark.svg">
  <img src="https://raw.githubusercontent.com/Cibisid/Cibisid/output/snake-light.svg" width="100%" alt="A snake eating my contribution graph">
</picture>

<p align="center"><sub>A snake eats my commits once a day. It is the only consumer of my work with 100% uptime.</sub></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/canary-dark.svg">
  <img src="assets/canary-light.svg" width="100%" alt="Canary rollout: 1%, 10%, 50%, 100%, promoted">
</picture>
