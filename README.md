<a href="https://cibisid.github.io"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg"><img src="assets/hero-light.svg" width="100%" alt="Cibi Siddarth. Software engineer building reliable AI systems."></picture></a>

<p align="center">
<a href="https://cibisid.github.io"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-portfolio-dark.svg"><img src="assets/btn-portfolio-light.svg" width="220" alt="Portfolio and live demos"></picture></a>
<a href="https://linkedin.com/in/cibi-siddarth"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-linkedin-dark.svg"><img src="assets/btn-linkedin-light.svg" width="220" alt="LinkedIn"></picture></a>
<a href="mailto:cibi.siddarth@icloud.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-email-dark.svg"><img src="assets/btn-email-light.svg" width="220" alt="Email me"></picture></a>
</p>

I build the unglamorous half of AI: the gates, gateways and evals that decide whether a model change is allowed anywhere near real users. Most of my work is making a system admit what it doesn't know, and then proving it in CI.

<sub>M.S. Computer Science (Data Science), University of North Florida · previously Software Engineer at Goldman Sachs · AWS Certified Machine Learning Engineer – Associate · Jacksonville, FL · open to AI/ML and backend engineering roles</sub>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/numbers-dark.svg"><img src="assets/numbers-light.svg" width="100%" alt="296 tests in public CI. 23 of 23 evals passing against a live model. 5 real bugs caught by evals after unit tests were green. Gateway overhead at most 1 ms for 99.7% of requests."></picture>

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/h-1-dark.svg"><img src="assets/h-1-light.svg" width="100%" alt="Shipped"></picture>

<p>
<a href="https://github.com/Cibisid/gauntlet"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-gauntlet-dark.svg"><img src="assets/card-gauntlet-light.svg" width="49.5%" alt="Gauntlet: eval-gated releases for LLM and agent systems. 129 tests, canary rollout with auto-rollback."></picture></a>
<a href="https://github.com/Cibisid/llm-gateway"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-llm-gateway-dark.svg"><img src="assets/card-llm-gateway-light.svg" width="49.5%" alt="LLM Gateway: one OpenAI-compatible connection to many providers. 167 tests, 23/23 evals against a live model."></picture></a>
</p>
<p>
<a href="https://github.com/Cibisid/trialbridge"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-trialbridge-dark.svg"><img src="assets/card-trialbridge-light.svg" width="49.5%" alt="TrialBridge: clinical trial matching from free-text patient notes. 2,344 trials indexed."></picture></a>
<a href="https://github.com/Cibisid/recovery-lab-ios"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-recovery-lab-dark.svg"><img src="assets/card-recovery-lab-light.svg" width="49.5%" alt="Recovery Lab: iPhone heart-rate recorder, built in CI without a Mac."></picture></a>
</p>

<p align="center">
<a href="https://github.com/Cibisid/gauntlet/actions/workflows/ci.yml"><img src="https://github.com/Cibisid/gauntlet/actions/workflows/ci.yml/badge.svg" alt="Gauntlet CI"></a>
&nbsp;
<a href="https://github.com/Cibisid/llm-gateway/actions/workflows/ci.yml"><img src="https://github.com/Cibisid/llm-gateway/actions/workflows/ci.yml/badge.svg" alt="LLM Gateway CI"></a>
<br>
<sub>Those badges are live. The cards link to the code, and the gateway has a <a href="https://cibisid.github.io/#demo-gateway">demo you can poke</a>.</sub>
</p>

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/h-2-dark.svg"><img src="assets/h-2-light.svg" width="100%" alt="Pick your path"></picture>

<details>
<summary><b>&nbsp;I'm a recruiter and I have 30 seconds</b></summary>
<br>

- **What I do:** backend and AI engineering in Python. LLM evaluation, RAG, agents, and the infrastructure around them.
- **Proof it works:** the projects above run their tests and evals in public CI. Click a badge.
- **Background:** M.S. Computer Science (Data Science), UNF, 2026. Software Engineer at Goldman Sachs, 2022–2024. AWS Certified Machine Learning Engineer – Associate.
- **Also:** runner-up, 2025 AI for Good Hackathon (State of Florida), modelling housing affordability.
- **Next step:** [portfolio with working demos](https://cibisid.github.io) or [LinkedIn](https://linkedin.com/in/cibi-siddarth).

</details>

<details>
<summary><b>&nbsp;I'm an engineer and I want receipts</b></summary>
<br>

- [`llm-gateway/app/router.py`](https://github.com/Cibisid/llm-gateway/blob/HEAD/app/router.py): alias → candidates → rank → try → fall back. Never imports a vendor SDK, never branches on a provider name.
- [`llm-gateway/eval/runner.py`](https://github.com/Cibisid/llm-gateway/blob/HEAD/eval/runner.py): the golden set and its scoring. Skips report as SKIP, never PASS, and the judge fails closed.
- [`llm-gateway/docs/design-decisions.md`](https://github.com/Cibisid/llm-gateway/blob/HEAD/docs/design-decisions.md): why there is no agent framework, and what would change my mind.
- [Gauntlet's README](https://github.com/Cibisid/gauntlet#readme): the gate's statistics, the real-model results, and a "known gaps" section I'd rather you read from me than find yourself.

Every README here has a "what is not verified" section. That is on purpose.

</details>

<details>
<summary><b>&nbsp;I'm just here for the bugs</b></summary>
<br>

All real, all caught by evals after the unit tests were green.

- **The judge that didn't believe the calendar.** My LLM judge failed a correct answer for "using a future date". It was, in fact, that date. The judge had worked out today's date from its training data. The fix was to tell it what day it is.
- **"Do not restart."** A search for *how do I restart a pump* matched the manual section that says *Do not restart*, because "do" looked like a rare and meaningful word.
- **40 out of 40, then 0 out of 20.** My prompt-injection detector caught every attack it had seen before and none of the ones it hadn't. It is now a monitored signal, not a gate, and the README says so.
- **Cheaper, also worse.** A smaller model cost 55% less per case and dropped exact match from 99.6% to 95.6%. The gate said no. That exchange is the terminal at the top of this page.

</details>

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/h-3-dark.svg"><img src="assets/h-3-light.svg" width="100%" alt="Toolbox"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/toolbox-dark.svg"><img src="assets/toolbox-light.svg" width="100%" alt="Daily: Python, FastAPI, PostgreSQL, pgvector, Docker, GitHub Actions. AI: LLM evaluation, RAG, MCP, agent orchestration, guardrails. Infra: AWS, Terraform, Kubernetes, Prometheus, Grafana. Also: SQL, TypeScript, Java, Swift."></picture>

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Cibisid/Cibisid/output/snake-dark.svg"><img src="https://raw.githubusercontent.com/Cibisid/Cibisid/output/snake-light.svg" width="100%" alt="A snake eating my contribution graph"></picture>

<p align="center"><sub>A snake eats my commits once a day. It is the only consumer of my work with 100% uptime.</sub></p>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/canary-dark.svg"><img src="assets/canary-light.svg" width="100%" alt="Canary rollout: 1%, 10%, 50%, 100%, promoted"></picture>
