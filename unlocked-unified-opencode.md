---
marp: true
theme: default
paginate: true
footer: "Norbel Ambanumben · GDG 2026 · Supercharging Dev Workflows with Open Code and AI"
style: |
  @import url('https://fonts.googleapis.com/css2?family=Google+Sans:wght@400;500;700&family=Roboto:wght@400;500;700&family=Roboto+Mono:wght@400;700&display=swap');

  /* ── GDG Brand Tokens ───────────────────────────── */
  :root {
    --g-blue:   #4285F4;
    --g-red:    #EA4335;
    --g-yellow: #FBBC04;
    --g-green:  #34A853;
    --g-blue-light:  #E8F0FE;
    --g-red-light:   #FCE8E6;
    --g-green-light: #E6F4EA;
    --surface:  #FFFFFF;
    --surface-2: #F8F9FA;
    --surface-3: #F1F3F4;
    --on-surface: #202124;
    --on-surface-2: #5F6368;
    --border: #DADCE0;
    --shadow: 0 1px 3px rgba(60,64,67,.15), 0 2px 6px rgba(60,64,67,.1);
  }

  /* ── Base section ───────────────────────────────── */
  section {
    background: var(--surface);
    color: var(--on-surface);
    font-family: 'Roboto', 'Google Sans', 'Segoe UI', sans-serif;
    padding: 40px 56px 36px;
    border-top: 5px solid var(--g-blue);
    position: relative;
  }

  /* Four-color GDG dot accent — bottom-right corner */
  section::before {
    content: '● ● ● ●';
    position: absolute;
    bottom: 18px;
    right: 56px;
    font-size: 10px;
    letter-spacing: 4px;
    background: linear-gradient(
      to right,
      var(--g-blue)   0%   25%,
      var(--g-red)    25%  50%,
      var(--g-yellow) 50%  75%,
      var(--g-green)  75%  100%
    );
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  /* Page number */
  section::after {
    color: var(--on-surface-2);
    font-size: 0.75em;
    font-family: 'Roboto', sans-serif;
  }

  /* ── Headings ───────────────────────────────────── */
  h1 {
    font-family: 'Google Sans', 'Roboto', sans-serif;
    color: var(--g-blue);
    font-size: 2.2em;
    font-weight: 700;
    line-height: 1.15;
    margin: 0 0 0.25em;
    letter-spacing: -0.01em;
  }

  h2 {
    font-family: 'Google Sans', 'Roboto', sans-serif;
    color: var(--on-surface);
    font-size: 1.55em;
    font-weight: 700;
    margin: 0 0 0.55em;
    padding-bottom: 0.3em;
    border-bottom: 3px solid var(--g-blue);
    letter-spacing: -0.01em;
  }

  h3 {
    font-family: 'Roboto', sans-serif;
    color: var(--g-blue);
    font-size: 1.0em;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    margin: 0.8em 0 0.3em;
  }

  /* ── Body text ──────────────────────────────────── */
  p {
    color: var(--on-surface);
    line-height: 1.65;
    margin: 0.4em 0;
    font-size: 0.95em;
  }

  strong { color: var(--g-blue); font-weight: 700; }

  em { color: var(--g-red); font-style: italic; }

  /* ── Lists ──────────────────────────────────────── */
  ul { list-style: none; padding-left: 0; margin: 0.3em 0; }

  ul li {
    padding: 0.28em 0 0.28em 1.5em;
    position: relative;
    font-size: 0.95em;
    line-height: 1.5;
    color: var(--on-surface);
  }

  ul li::before {
    content: '';
    position: absolute;
    left: 0;
    top: 0.65em;
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: var(--g-blue);
  }

  ol { padding-left: 1.4em; margin: 0.3em 0; }

  ol li {
    font-size: 0.95em;
    line-height: 1.55;
    padding: 0.2em 0;
    color: var(--on-surface);
  }

  /* ── Blockquote ─────────────────────────────────── */
  blockquote {
    border-left: 4px solid var(--g-blue);
    background: var(--g-blue-light);
    border-radius: 0 6px 6px 0;
    padding: 0.65em 1em;
    margin: 0.6em 0 0;
    color: var(--on-surface);
    font-size: 0.9em;
  }

  blockquote p { margin: 0; font-size: 1em; }

  blockquote strong { color: var(--g-blue); }

  /* ── Code ───────────────────────────────────────── */
  code {
    background: var(--surface-3);
    color: #1967D2;
    font-family: 'Roboto Mono', 'Fira Code', monospace;
    padding: 0.1em 0.4em;
    border-radius: 4px;
    font-size: 0.88em;
    border: 1px solid var(--border);
  }

  pre {
    background: #1E1E2E !important;
    border-radius: 8px;
    padding: 1em 1.4em;
    border-left: 4px solid var(--g-green);
    box-shadow: var(--shadow);
  }

  pre code {
    background: none;
    border: none;
    padding: 0;
    font-size: 0.95em;
    color: #A6E3A1;
  }

  /* ── Tables ─────────────────────────────────────── */
  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.82em;
    margin-top: 0.4em;
    box-shadow: var(--shadow);
    border-radius: 8px;
    overflow: hidden;
  }

  thead tr {
    background: var(--g-blue);
  }

  thead th {
    color: #FFFFFF;
    font-weight: 700;
    padding: 0.55em 0.9em;
    text-align: left;
    font-size: 0.88em;
    letter-spacing: 0.03em;
    font-family: 'Google Sans', 'Roboto', sans-serif;
  }

  tbody tr { border-bottom: 1px solid var(--border); }

  tbody tr:nth-child(even) { background: var(--surface-2); }

  tbody td {
    padding: 0.48em 0.9em;
    color: var(--on-surface);
    vertical-align: middle;
  }

  tbody tr td:first-child { font-weight: 600; color: var(--on-surface); }

  /* Highlight first data row (OpenCode) */
  tbody tr:first-child { background: var(--g-blue-light); }
  tbody tr:first-child td { color: var(--on-surface); }
  tbody tr:first-child td:first-child { color: var(--g-blue); font-weight: 700; }

  /* ── Stat cards ─────────────────────────────────── */
  .stat-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1em;
    margin-top: 0.6em;
  }

  .stat-box {
    background: var(--surface);
    border: 1px solid var(--border);
    border-top: 4px solid var(--g-blue);
    border-radius: 8px;
    padding: 1em 0.8em 0.9em;
    text-align: center;
    box-shadow: var(--shadow);
  }

  .stat-box:nth-child(3n+2) { border-top-color: var(--g-red); }
  .stat-box:nth-child(3n+3) { border-top-color: var(--g-green); }

  .stat-number {
    font-size: 2em;
    font-weight: 700;
    color: var(--g-blue);
    line-height: 1;
    font-family: 'Google Sans', 'Roboto', sans-serif;
  }

  .stat-box:nth-child(3n+2) .stat-number { color: var(--g-red); }
  .stat-box:nth-child(3n+3) .stat-number { color: var(--g-green); }

  .stat-label {
    font-size: 0.7em;
    color: var(--on-surface-2);
    margin-top: 0.35em;
    text-transform: uppercase;
    letter-spacing: 0.07em;
    font-weight: 500;
  }

  /* ── Model tags ─────────────────────────────────── */
  .tag {
    display: inline-block;
    background: var(--g-blue-light);
    border: 1px solid var(--g-blue);
    color: var(--g-blue);
    border-radius: 16px;
    padding: 0.18em 0.75em;
    font-size: 0.78em;
    font-weight: 600;
    font-family: 'Roboto Mono', monospace;
    margin: 0.2em 0.15em;
  }

  /* ── Two-column layout ──────────────────────────── */
  .two-col {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.4em;
    align-items: start;
    margin-top: 0.4em;
  }

  .two-col img,
  .two-col svg {
    width: 100%;
    height: auto;
  }

  /* ── Footer ─────────────────────────────────────── */
  footer {
    color: var(--on-surface-2);
    font-size: 0.72em;
  }

  /* ── Title slide ────────────────────────────────── */
  section.title-slide {
    background: #4285F4;
    border-top: none;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 56px 64px;
  }

  section.title-slide::before {
    content: '● ● ● ●';
    position: absolute;
    top: 28px;
    right: 56px;
    bottom: auto;
    font-size: 13px;
    letter-spacing: 6px;
    background: linear-gradient(
      to right,
      #ffffff 0%   25%,
      #EA4335 25%  50%,
      #FBBC04 50%  75%,
      #34A853 75%  100%
    );
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  section.title-slide h1 {
    color: #FFFFFF;
    font-size: 2.5em;
    font-weight: 700;
    line-height: 1.15;
    text-shadow: 0 2px 8px rgba(0,0,0,0.3);
  }

  section.title-slide h3 {
    color: #90CAF9;
    text-transform: uppercase;
    letter-spacing: 0.12em;
    font-size: 0.85em;
    margin-bottom: 1.2em;
  }

  section.title-slide p,
  section.title-slide strong {
    color: #E3F2FD;
    font-size: 1.05em;
    font-weight: 400;
  }

  section.title-slide strong {
    color: #FFFFFF;
    font-weight: 600;
  }

  section.title-slide::after { color: rgba(255,255,255,0.5); }

  /* ── Q&A / closing slide ────────────────────────── */
  section.qna-slide {
    background: #34A853;
    border-top: none;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 56px 64px;
  }

  section.qna-slide::before {
    content: '● ● ● ●';
    position: absolute;
    top: 28px;
    right: 56px;
    bottom: auto;
    font-size: 13px;
    letter-spacing: 6px;
    background: linear-gradient(
      to right,
      #ffffff 0%   25%,
      #EA4335 25%  50%,
      #FBBC04 50%  75%,
      #34A853 75%  100%
    );
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  section.qna-slide h1 {
    color: #FFFFFF;
    font-size: 3em;
    font-weight: 700;
  }

  section.qna-slide h3 {
    color: #90CAF9;
    font-size: 0.9em;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    margin-top: 1.2em;
  }

  section.qna-slide p,
  section.qna-slide ul li,
  section.qna-slide strong {
    color: #E3F2FD;
    font-size: 1em;
  }

  section.qna-slide ul li::before {
    background: #90CAF9;
  }

  section.qna-slide code {
    background: rgba(255,255,255,0.15);
    color: #FFFFFF;
    border-color: rgba(255,255,255,0.3);
  }

  section.qna-slide blockquote {
    background: rgba(255,255,255,0.1);
    border-left-color: #90CAF9;
    color: #E3F2FD;
  }

  section.qna-slide::after { color: rgba(255,255,255,0.4); }
---

<!-- _class: title-slide -->
<!-- _paginate: false -->
<!-- _footer: "" -->

### GDG Developer Talk · 2026

# Unlocked & Unified:
# Supercharging Dev Workflows
# with OpenCode and AI

**Why OpenCode is the Future of AI-Assisted Development**

<!--
Welcome everyone. Today, we're talking about a massive shift in how we write code. We are navigating a sea of AI tools, fragmented IDEs, autonomous agents, and competing model providers. It's chaotic. Today, I'm going to introduce you to a paradigm shift called 'Unlocked & Unified,' and show you exactly why OpenCode is the ultimate way to supercharge your developer workflows.
-->

---

<!-- _paginate: false -->
<!-- _footer: "" -->

## Meet Your Presenter

### Norbel Ambanumben
**Software Engineer**

- **Mobile & Cross-Platform** specialist — Kotlin, Swift, Flutter
- **10+ years** shipping Android, iOS & KMP apps
- Core contributor on **OONI Probe** — measuring internet censorship in 200+ countries
- Contributor to **Tor Project** — open-source anonymity network
- Works on **Internet Freedom Tools**: OONI, LEAP, Bitmask VPN
- Infrastructure: Docker · K8s · Terraform · CI/CD

`www.norbel.ambanumben.net` · `norbel@ambanumben.net`

<!--
My name is Norbel Ambanumben. I'm a Software Engineer specializing in mobile and cross-platform development — Kotlin, Swift, Flutter. I've spent 10+ years shipping Android, iOS, and KMP apps. I contribute to the Tor Project and OONI Probe, which measures internet censorship in over 200 countries, and Bitmask VPN. I care deeply about open-source tooling, privacy-first architecture, and developer sovereignty — which is exactly why I'm excited to talk about OpenCode today.
-->

---

> *"The monolithic, single-provider AI coding assistant? That era's over."*

<br>

**Today's agenda:**

- The fragmentation problem breaking modern dev teams
- What OpenCode is — and why it's different
- Model freedom, privacy-first architecture, and parallel agents
- Head-to-head: OpenCode vs Cursor vs Copilot vs Codeium
- Live numbers and the path forward

<!--
Welcome everyone. Today, we're talking about a massive shift in how we write code. We are navigating a sea of AI tools, fragmented IDEs, autonomous agents, and competing model providers. It's chaotic. Today, I'm going to introduce you to a paradigm shift called 'Unlocked & Unified,' and show you exactly why OpenCode is the ultimate way to supercharge your developer workflows.
-->

---

## The Fragmentation Problem

<img src="assets/fragmentation-problem.svg" width="65%">

> *+**23.7%** security vulnerabilities in AI-assisted code when teams lose control of their toolchain.*

<!--
Right now, the AI tooling ecosystem is incredibly fragmented. You have AI-native IDEs like Cursor forcing you to abandon your setup. You have GitHub Copilot locking you into a specific ecosystem — charging $39/mo for Pro+ — and forcing you to wait for model updates. You have subscription fatigue from paying for ChatGPT Plus, a Copilot license, and maybe an Anthropic API key separately. And worst of all: privacy concerns. You are locking your workflow into closed-source black boxes. We need unification.
-->

---

## Enter OpenCode — Where It Runs

<div class="two-col">
<div>

Open-source AI coding agent. Built in **TypeScript**. MIT licensed. Zero vendor lock-in.

- Terminal-first TUI with Vim-like keybindings
- Native **Desktop app** — macOS, Windows, Linux
- Works in **Any IDE** via extension
- **[opencode.ai](https://opencode.ai)** · `github.com/anomalyco/opencode`

</div>
<div>

![where-it-runs](assets/where-it-runs.svg)

</div>
</div>

<!--
Enter OpenCode. OpenCode is an open-source coding agent built in TypeScript, available at opencode.ai and github.com/anomalyco/opencode. It's designed to live wherever you do. Whether you prefer the terminal, your existing IDE, or their dedicated desktop app, OpenCode adapts to you — not the other way around. It features a polished terminal-first TUI with Vim keybindings.
-->

---

## Enter OpenCode — Built for Developers

<div class="two-col">
<div>

- **LSP integration** — language servers auto-loaded for full codebase context
- Session persistence via **SQLite** — resume exactly where you left off

</div>
<div>

![built-for-developers](assets/built-for-developers.svg)

</div>
</div>

<!--
OpenCode has deeply integrated Language Server Protocol intelligence so the AI understands your codebase context natively. SQLite-backed session persistence means you never lose your place — resume any session exactly where you left off, across any device.
-->

---

## Enter OpenCode — How It Works

Two modes. One key to switch between them.

| Mode | What It Does |
| :--- | :--- |
| **Plan mode** | Read-only analysis — the agent maps your codebase architecture without touching a single file |
| **Build mode** | Full execution — multi-file edits, code generation, test runs |

<!--
Plan mode lets the agent analyze architecture without making modifications — Build mode is where it actually executes real code changes. Toggle between them with a single key at any point during your session.
-->

---

## Enter OpenCode — Beyond the Basics

<div class="two-col">
<div>

- **Multi-session:** Run multiple AI agents **in parallel** on the same project simultaneously
- **Image inputs:** Paste screenshots, diagrams, or mockups directly into the chat
- **MCP servers:** Extend the agent with custom tools and integrations via `opencode.json`

</div>
<div>

![beyond-the-basics](assets/beyond-the-basics.svg)

</div>
</div>

<!--
OpenCode supports multi-session workflows — you can have three different AI agents tackling three different bug fixes in parallel on the same project. Image inputs let you drop in a screenshot or wireframe and have the agent build from it. Plugin extensibility via MCP servers means you can bolt on any custom tooling your team needs through a simple opencode.json config.
-->

---

## Any Model. Any Provider. **Unlocked.** *(1/2)*

<!-- _footer: "" -->

**BYOK — no new subscriptions required.**

- **ChatGPT Plus / Pro** — log in, done
- **GitHub Copilot** — plug it in, done
- **Anthropic / Gemini API keys** — direct access
- **Free models** — zero cost, out of the box

> *Stop paying twice. One tool surfaces everything you already have.*

<!--
This is where 'Unlocked' comes in. Stop paying for a new AI IDE subscription on top of the subscriptions you already have. OpenCode lets you bring your own keys and existing logins. Already paying for ChatGPT Plus or GitHub Copilot? Just connect them through OpenCode at zero additional cost.
-->

---

## Any Model. Any Provider. **Unlocked.** *(2/2)*

<div class="two-col">
<div>

**Your code never touches OpenCode servers.**

- Direct API calls — no intermediary
- No platform markup on tokens
- No vendor reading your code
- 100% auditable — fully open source

</div>
<div>

![byok-architecture](assets/byok-architecture.svg)

</div>
</div>

<!--
This is the key architectural difference. When you use Cursor or Codeium, your code passes through their proprietary servers before reaching the LLM. With OpenCode, the agent on your local machine talks directly to the provider API. Your code never touches OpenCode infrastructure. And since the entire thing is open source, you can audit every byte of that flow.
-->

---

## Any Model. Any Provider. **Local & Offline.**

<div class="two-col">
<div>

For teams that need **absolute data sovereignty.**

- **75+ providers** via Models.dev — switch in seconds
- **Ollama** — fully local, air-gapped, zero leakage
- Hot-swap models mid-session

<span class="tag">Claude 3.5</span> <span class="tag">GPT-4o</span> <span class="tag">Gemini 1.5</span> <span class="tag">Llama 3</span> <span class="tag">Mistral</span> <span class="tag">+ 70 more</span>


</div>
<div>

![local-offline](assets/local-offline.svg)
> *One tool. Every model. Your keys. Your rules.*

</div>
</div>

<!--
And for absolute air-gapped security, you can run completely local models via Ollama with zero data leakage. Over 75 LLM providers are supported — you can switch in seconds with zero reconfiguration. Want to use Claude 3.5 Sonnet today and Gemini 1.5 Pro tomorrow? OpenCode makes it trivial.
-->

---

## OpenCode Zen & GitHub Actions

**OpenCode Zen** — zero-friction model access for teams.

- Handpicked, benchmarked models optimized *specifically* for coding
- No API key management, no model selection paralysis
- Premium performance, pay only for what you use

**GitHub Actions — `/opencode` native**

Type `/opencode` in any PR or issue comment. The agent triages, branches, implements the fix, and submits a PR — ready for your review.

<!--
For those who don't want to fiddle with APIs, there's OpenCode Zen — a handpicked, heavily benchmarked suite of models guaranteed to give you the best coding performance. OpenCode also integrates natively with GitHub Actions: just type /opencode in a PR comment and the agent will autonomously triage, branch, and submit a fix.
-->

---

## Collaboration — Share Links

<div class="two-col">
<div>

- Instantly share a live session link with any teammate
- They see the full agent history — no context lost
- Perfect for async debugging and pair reviews

</div>
<div>

![collaboration-share-links](assets/collaboration-share-links.svg)

</div>
</div>

<!--
When you hit a wall, share a live link to your AI session with a teammate. They get the full context — no re-explaining needed.
-->

---

## Collaboration — Zero Data Retention

<div class="two-col">
<div>

- Your code makes **direct API calls only** — never touches OpenCode servers
- No code stored, no context stored. Ever.
- Open-source: audit every line yourself

</div>
<div>

![collaboration-privacy-zero-data](assets/collaboration-privacy-zero-data.svg)

</div>
</div>

<!--
Strict privacy-first architecture — no code or context data is ever stored on OpenCode infrastructure.
-->

---

## Solving "Context Rot" with GSD

Long AI sessions degrade as context windows fill. OpenCode pairs with **GSD** to fix this.

<img src="assets/gsd-workflow.svg" width="70%">

<!--
When you hit a wall, share a live link to your AI session with a teammate. And all of this is built on a strict privacy-first architecture — no code or context data is ever stored. For long sessions, the GSD workflow integration solves context rot by forcing isolated discuss-plan-execute-verify loops in fresh context windows.
-->

---

## By the Numbers — Community

<div class="stat-grid">

<div class="stat-box">
<div class="stat-number">140K+</div>
<div class="stat-label">GitHub Stars</div>
</div>

<div class="stat-box">
<div class="stat-number">6.5M+</div>
<div class="stat-label">Monthly Developers</div>
</div>

<div class="stat-box">
<div class="stat-number">850+</div>
<div class="stat-label">Open Source Contributors</div>
</div>

</div>

> *Not a VC-funded black box. A community-backed open-source powerhouse that won't vanish when the funding runs out.*

<!--
Don't just take my word for it. In a sea of closed-source startups, OpenCode has massive open-source traction. With over 140,000 GitHub Stars at github.com/anomalyco/opencode, it vastly outpaces its competitors. Backed by 850 contributors and trusted by 6.5 million developers every month, this is a community-driven powerhouse.
-->

---

## By the Numbers — Productivity

<div class="stat-grid">

<div class="stat-box">
<div class="stat-number">31.4%</div>
<div class="stat-label">Avg Productivity Increase</div>
</div>

<div class="stat-box">
<div class="stat-number">55%</div>
<div class="stat-label">Faster Task Completion</div>
</div>

<div class="stat-box">
<div class="stat-number">75%</div>
<div class="stat-label">Reduction in Repetitive Tasks</div>
</div>

</div>

> *"By 2026, developers no longer write code from scratch — they direct, review, and optimize AI-generated code. **90% of code will be AI-generated.***"*

<!--
Don't just take my word for it. In a sea of closed-source startups, OpenCode has massive open-source traction. With over 140,000 GitHub Stars at github.com/anomalyco/opencode, it vastly outpaces its competitors. Backed by 850 contributors and trusted by 6.5 million developers every month, this is a community-driven powerhouse. And the productivity data is clear: developers using AI coding assistants report a 31.4% average productivity increase, up to 55% faster task completion, and 75% reduction in repetitive toil. The 2026 forecast is stark — 90% of code will be AI-generated. The only question is: which AI toolchain do you trust?
-->

---

## Head-to-Head: Openness (1/2)

| Feature | **OpenCode** | Cursor | GitHub Copilot | Codeium |
| :--- | :--- | :--- | :--- | :--- |
| **Open Source** | ✅ MIT License | ❌ Closed | ❌ Closed | ❌ Closed |
| **GitHub Stars** | **140,000+** | N/A | N/A | ~2,000 |
| **Direct API (No Proxy)** | ✅ Always | ❌ Routed | ❌ Routed | ❌ Routed |

> *OpenCode is the only tool that never routes your code through a third-party server.*

<!--
Let's start with the fundamentals. OpenCode is MIT-licensed — you can read, fork, and audit every line. It's the only tool in this comparison making direct API calls with no intermediary proxy. Cursor, Copilot, and Codeium all route your code through their own servers.
-->

---

## Head-to-Head: Editor Freedom (2/2)

| Feature | **OpenCode** | Cursor | GitHub Copilot | Codeium |
| :--- | :--- | :--- | :--- | :--- |
| **Supported Editors** | Terminal, Desktop, **ANY IDE** | Cursor IDE only | VS Code, JetBrains | Most IDEs |
| **Model Support** | **75+ providers** | Proprietary mix | OpenAI / Claude / Gemini | Proprietary mix |

> *OpenCode is the only option that works in your existing environment — no editor migration required.*

<!--
On editor freedom: Cursor forces you to abandon your IDE and use their proprietary fork of VS Code. OpenCode works in your terminal, a dedicated desktop app, or any IDE you already use — with 75+ model providers, hot-swappable mid-session.
-->

---

## Head-to-Head: Power Features

| Feature | **OpenCode** | Cursor | GitHub Copilot | Codeium |
| :--- | :--- | :--- | :--- | :--- |
| **Local / Offline AI** | ✅ Via Ollama | ❌ | ❌ | ❌ |
| **Parallel Agents** | ✅ Multi-session | ❌ | ❌ | ❌ |
| **Plan / Build Modes** | ✅ Tab-toggle | ❌ | ❌ | ❌ |
| **GitHub Actions** | ✅ `/opencode` | ❌ | ⚠️ Limited | ❌ |
| **Session Sharing** | ✅ Live links | ❌ | ❌ | ❌ |

> *2026 study: OpenCode's Playwright/Chromium runtime reads JS-rendered docs — competitors can't.*

<!--
OpenCode is the only tool here with true parallel agent sessions and local model support via Ollama. Plan mode lets the AI analyze architecture without touching files; Build mode executes real multi-file changes — toggled with a single key. Native GitHub Actions integration lets the agent triage, branch, and submit fixes autonomously. Session sharing gives any teammate instant full context via a live link. A 2026 empirical study also confirmed OpenCode's Headless Chromium runtime is vastly superior at reading modern JS-rendered documentation portals.
-->

---

## Pricing: OpenCode

| Tier | Cost | What You Get |
| :--- | :--- | :--- |
| **OpenCode Core** | **Free** | Open source · free models · local models · BYO keys |
| **OpenCode Zen** | Usage-based | Handpicked, benchmarked models — pay only what you use |

*Already paying for ChatGPT Plus or GitHub Copilot?*
*Plug them straight into OpenCode — **zero extra cost.***

<!--
OpenCode's core agent is fundamentally free and open-source. If you already pay for ChatGPT Plus or Copilot, you plug them in at zero extra cost. For managed, benchmarked reliability, OpenCode Zen is pay-per-usage — no seat fees, no surprise invoices. The barrier to entry is zero.
-->

---

## Pricing: The Competition

| Provider | Cost / Month | Limitation |
| :--- | :--- | :--- |
| Cursor Pro | $20 / seat | Locked to their editor fork |
| GitHub Copilot | $10–$19 / seat | Limited model access per tier |
| GitHub Copilot Pro+ | **$39 / seat** | Broader models — still ecosystem-locked |
| Codeium | Free / $15 Pro | Proprietary models only |

*Every one of these routes your code through **their** servers.*

<!--
If you adopt Cursor or Copilot Pro+ across an engineering team, you're adding thousands of dollars in monthly SaaS overhead on top of the API costs you're already paying. And every single one routes your code through their proprietary servers. With OpenCode, that line item disappears entirely.
-->

---

## The Cost of Staying Locked In

<div class="two-col">
<div>

What proprietary tooling actually costs a team:

| Team Size | Cursor Pro | Copilot Pro+ | OpenCode |
| :--- | :--- | :--- | :--- |
| 10 devs | $2,880 / yr | $4,680 / yr | **$0** |
| 25 devs | $6,000 / yr | $11,700 / yr | **$0** |
| 50 devs | $12,000 / yr | $23,400 / yr | **$0** |


</div>
<div>

![cost-comparison](assets/cost-comparison.svg)
> **With OpenCode:** Reuse ChatGPT Plus or Copilot subscriptions your team already pays for. Marginal tool cost: **$0.**

</div>
</div>

<!--
If you adopt Cursor or Copilot Pro+ across an entire engineering team, you're adding thousands of dollars in monthly SaaS overhead — $2,880 a year just for Cursor on a 10-person team. At 50 devs on Copilot Pro+, that's $23,400 per year before any actual API costs. OpenCode eliminates that line item entirely.
-->

---

## The Verdict

- **Future-proof your stack** — No editor lock-in, no model lock-in, no platform dependency
- **Eliminate SaaS bloat** — Reuse subscriptions you already pay for; marginal cost → $0
- **Keep your code private** — Direct API calls, open-source transparency, full offline capability
- **Scale your output** — Parallel multi-session agents + GSD workflow = maximum throughput

> *OpenCode is not just an AI tool — it is the ultimate orchestration layer for modern development.*

<!--
To wrap up: The AI tooling wars are just beginning. Locking your team into a proprietary IDE or a single model provider today is a mistake you will spend years unwinding. OpenCode gives you an unlocked, unified workflow. It brings the AI to where you are already working, utilizes the best models on the market seamlessly, respects your privacy, and saves you money.
-->

---

## Get Started Tonight

The AI tooling wars are just beginning. Don't lock your team in.

**Install in 30 seconds:**

```bash
curl -fsSL https://opencode.ai/install | bash
```

- Works immediately with free models — no API key required
- Plug in your existing ChatGPT Plus or Copilot account
- Or run fully local via Ollama — zero setup, zero cost, zero data leakage

> **opencode.ai** · `github.com/anomalyco/opencode`

<!--
To wrap up: The AI tooling wars are just beginning. Locking your team into a proprietary IDE or a single model provider today is a mistake you will spend years unwinding. OpenCode gives you an unlocked, unified workflow. It brings the AI to where you are already working, utilizes the best models on the market seamlessly, respects your privacy, saves you money, and scales with parallel agents. OpenCode is not just a tool — it is the orchestration layer for how modern engineering teams will operate.
-->

---

<!-- _paginate: false -->
<!-- _class: qna-slide -->
<!-- _footer: "" -->

# Questions?

**Resources:**

- `opencode.ai` — Home, documentation & install guide
- `github.com/anomalyco/opencode` — Source code · 140K+ ⭐
- `opencode.ai/docs` — MCP servers, slash commands, hooks
- `models.dev` — Browse all 75+ supported LLM providers

### Built for developers. By developers. Forever open.

> *"Unlocked & Unified"* — GDG Developer Talk · 2026

<!--
Thank you for your time. I'd love to open the floor to any questions about deployment, model integration, or transitioning your current workflows to OpenCode. Whether you're a team of one or a hundred, the path forward is open, transparent, and yours to control.
-->
