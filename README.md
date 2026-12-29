# Hi.

Oh.

You're here.

Give me a second. I was doing something.

<p align="center">
  <a href="https://ayeshamashiat.github.io/ayeshamashiat/desktop.svg">
    <img src="assets/desktop.svg?v=12" width="100%" alt="Ayesha's desktop with six windows: coding, reading, making cha, an evals notebook, nuclear accidents and questionable decisions. She pokes at a few of them, notices you, hastily minimizes everything, and does it all again.">
  </a>
</p>

### ⌁ Anyway.

I'm **Ayesha**.

I build software, and the software I care most about is the kind that stands between an AI system and a bad outcome.

My research interest is **AI safety**, mostly the **defensive** side: guards, monitors and security gates for models and agents. The other half is **LLM evaluations**, because a guard you haven't measured is just a guess.

I'm open to other research too, especially anywhere safety meets agents, grounding or low-resource languages.

<img src="assets/h-research.svg?v=1" width="100%" alt="What I work on">

<img src="assets/research.svg?v=1" width="100%" alt="Research interests. Focus: defensive AI safety, meaning guards, monitors and security gates that hold when someone is actively trying to get past them. Focus: LLM evaluations, meaning test sets and red-team evals that measure what a model does, not what it claims to do. Open to: agent security, hallucination and grounding, robustness, low-resource language safety.">

The question behind most of what I build:

```text
can an agent be stopped before it installs malware?     → Bouncer       92% caught, blocklist 0%
can a model say "I don't know" instead of inventing?    → PetniHunter   91.9 F, 0.1% false accepts
can the numbers come from tools, not from the model?    → AgriSense     the LLM writes words, tools write numbers
```

Building the guard is half the work. The other half is the test set that tells you whether it actually holds.

<img src="assets/h-built.svg?v=5" width="100%" alt="Things I've built">

<sub><code>01</code> · defensive safety: agent security</sub>

### [Bouncer](https://github.com/ayeshamashiat/Bouncer)

A security gate for AI agents. Before one installs a third-party skill, Bouncer checks it against a **threat graph** and answers `ALLOW`, `ASK` or `BLOCK`.

`FastAPI` `FalkorDB` `React` `Cytoscape.js` `MCP` `Claude Code hooks`

Blocklists only catch what's already known. So instead of listing bad skills, it maps how accounts, domains, IPs and payloads connect.

```text
skill → shared infrastructure → known malware
2 hops = BLOCK · 3-4 hops = ASK
```

Weakly connected components cluster reports into campaigns automatically. **92%** detection on hidden malware, versus **0%** for a plain blocklist. Suspicious instructions are read without ever being executed.

<sub><code>02</code> · evals + defensive safety: hallucination guard</sub>

### [PetniHunter](https://github.com/ayeshamashiat/PetniHunter)

A hallucination guard for a **Bangla** language model, and the eval to prove it works. Ask about a writer who doesn't exist and it refuses instead of inventing one.

`Python` `Qwen3.5-4B` `Wikidata` `bn.wikipedia`

```text
question → (entity, property) → spelling-tolerant search
         → title similarity → Wikidata type check
         → refuse · redirect · rescue
```

**91.9 F-score** on 2,367 test items with **0.1%** false acceptances. It never silently swaps in a similar name, and it can tell "not found" from "network down".

<sub><code>03</code> · grounding: numbers come from tools, not the model</sub>

### [AgriSense](https://github.com/ayeshamashiat/CommittedToConflict_AgriSense)

An autonomous farming advisor for smallholder farmers in Bangladesh.

`FastAPI` `ChromaDB` `RAG` `Tool-calling agent` `React` `Web Speech API`

An agent with a tool registry (weather, finance, irrigation, pest risk, marketplace, disease detection) and persistent farmer memory.

**The LLM writes the words. The tools produce every number.** Weather alerts shift the real season plan, it works in Bengali by voice, and every estimate says how uncertain it is.

<sub><code>04</code> · on-device: fine-tuned, quantized, offline</sub>

### [Touch Grass, Babu](https://github.com/ayeshamashiat/Touch-Grass-Babu)

An Android app where an AI mom roasts you for doomscrolling, then locks the app until you go outside.

`Kotlin` `llama.cpp (NDK)` `LoRA` `GGUF` `ML Kit` `WorkManager`

A fine-tuned **Qwen 3.5-4B**, quantized and running **fully offline** on the phone. The app has no internet permission.

```text
3,700-token prompt → distilled into the weights → 4B model → phone
```

Roasts are pre-generated while charging, and on-device vision checks your photo for sky and grass.

<sub>Older work: [CareerPilot](https://github.com/ayeshamashiat/CareerPilor_CodeSprint) (RAG career assistant) · [Jobscape](https://github.com/ayeshamashiat/Jobscape_Backend) (FastAPI, PostgreSQL, spaCy) · [PAMS](https://github.com/ayeshamashiat/PAMS_Backend) (Node, MongoDB, RBAC thesis workflow)</sub>

<img src="assets/h-work.svg?v=5" width="100%" alt="Day job">

<img src="assets/work.svg?v=2" width="100%" alt="Software Engineering Intern at RedDot Digital Limited, Dhaka, since September 2026, in the AI and Automation Team (ESD Division) under a Lead Software Engineer. Shipped features for a Change Request on Smart eCRM for Smart Cambodia, and did QA for Lenden, Prime Bank&#39;s mobile financial service.">

My first real job. Turns out production code is a lot less forgiving than hackathon code.

<img src="assets/h-toolbox.svg?v=5" width="100%" alt="My toolbox">

<img src="assets/toolbox.svg?v=2" width="100%" alt="Toolbox: Python, JavaScript, SQL; FastAPI, Node.js, Express; PostgreSQL, MongoDB, MySQL; safety and evals: LLM evals, guardrails, hallucination detection, agent security; AI/ML: LoRA, llama.cpp, GGUF, RAG, spaCy, Sentence Transformers; Docker, AWS, Nginx, GitHub Actions.">

<img src="assets/h-contributions.svg?v=5" width="100%" alt="My contributions">

<!-- ACTIVITY:START -->
<!-- generated by scripts/activity.py every night; edits in here get overwritten -->

<p align="center">
  <img src="assets/street.svg?v=2026-12-28" width="100%" alt="Load-shedding street: one building for each of the last 42 nights in Dhaka. Lit windows mean I contributed on GitHub that day; dark flats mean I didn&#x27;t. Lights on 7 of 42 nights, longest run 1, brightest night 19 Dec with 3 contributions. Shops run along the ground floor with flats above, open and lit on IPS through the load shedding. The shops have Bangla signboards: Allah&#x27;r Daan Biryani House, Mamar Cha Stall, Bhai Bhai Pharmacy, Priyo Library &amp; Stationery, Bismillah Auto Repairs, Mayer Doa Store, Madina Sweets, Abbas Auto Repair, New Modern Tailors. Each shop looks like itself: degs and tables at the biryani house, shelves of medicine at the pharmacy, a library with a glass door, a departmental store with a glass front and aisles, garages full of tools, a glass case of sweets, and a tailor&#x27;s with mannequins. The cha stall never closes; it runs on a hurricane lantern. Also: crows on the electric wires, laundry drying on the roofs, a mosque behind, and on the street just a green CNG and a cycle rickshaw with a painted hood.">
</p>
<!-- ACTIVITY:END -->

<img src="assets/h-status.svg?v=5" width="100%" alt="Status report">

<img src="assets/status.svg?v=3" width="100%" alt="17+ repositories. 3 hackathon finals. 1 top 100. Top 100: Solvio AI Hackathon 2025. Finalist: CodeSprint, Inter-IUT Hackathon, top 14 among top 50. Finalist: SUST CSE Carnival Hackathon, top 50 among 450+ submissions. Finalist: IUT 12th ICT Fest, Agentic AI Hackathon, top 20 among 700+ submissions.">

Three finalist finishes.

One Top 100 placement.

And apparently a growing collection of certificates.

<img src="assets/h-open.svg?v=5" width="100%" alt="Currently open">

<img src="assets/open.svg?v=4" width="100%" alt="Evals for LLM agents: misuse, tool abuse, refusals. A stack of AI safety papers, one tab each. One extremely fast-paced thriller.">

One of these is going significantly better than the others.

I will not tell you which one.

<img src="assets/h-still-here.svg?v=5" width="100%" alt="You're still here">

Okay.

So either:

<p align="center">
  <img src="assets/options.svg?v=3" width="100%" alt="A) something here caught your attention. B) you clicked by accident. C) you were intrigued by my profile pic. D) you also have too many tabs open.">
</p>

Honestly, all four are valid.

If you want to talk about AI safety, evals, something I'm building, something you're building, or how I ended up reading some extremely niche historical fact at 2 AM—

<h2 align="center">say hi.</h2>

<p align="center">
  <a href="https://www.linkedin.com/in/ayesha-mashiat-89915429a/"><img src="assets/linkedin.svg?v=3" alt="LinkedIn: connect" height="44"></a>
  &nbsp;
  <a href="https://dev.to/ayeshamashiat"><img src="assets/devto.svg" alt="DEV: ayeshamashiat" height="44"></a>
  &nbsp;
  <a href="https://www.facebook.com/ayesha.mashiat"><img src="assets/facebook.svg?v=3" alt="Facebook: find me" height="44"></a>
  &nbsp;
  <a href="https://instagram.com/_.ayshiat._"><img src="assets/instagram.svg?v=3" alt="Instagram: __.ayshiat.__" height="44"></a>
</p>

<p align="center">
  <a href="mailto:ayesha.mashiat019@gmail.com"><img src="assets/email.svg" alt="Email: ayesha.mashiat019@gmail.com" height="44"></a>
  &nbsp;
  <a href="https://ayeshamashiatportfolio.onrender.com/"><img src="assets/portfolio.svg" alt="Portfolio: see my work" height="44"></a>
</p>

<p align="center"><sub><a href="mailto:ayesha.mashiat019@gmail.com">ayesha.mashiat019@gmail.com</a> · <a href="https://ayeshamashiatportfolio.onrender.com/">ayeshamashiatportfolio.onrender.com</a></sub></p>

<br>

<p align="center">
  <b>Thanks for snooping around.</b><br>
  <sub>You may now return to whatever you were supposed to be doing.</sub>
</p>
