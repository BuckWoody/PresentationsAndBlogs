# Workshop: Shut The Front Door

#### <i>A Security Course from Buck Woody and David Seis</i>

<p style="border-bottom: 1px solid lightgrey;"></p>

<img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/textbubble.png"> <h2>Module 05: Securing Against AI Agentic Attacks</h2>

AI assistants and "agents" — software that can read your email, browse the web, call APIs, run code, or query your database on your behalf — are now a normal part of many environments. They also introduce a new-looking attack surface. This module explains how agentic attacks actually work, and makes the point explicit: **the overwhelming majority of them succeed by exploiting the same weaknesses covered in Modules 01-04** (unvalidated input, excess privilege, weak authentication, lack of monitoring) rather than some exotic new flaw. If you've done the work in this course, you are already most of the way to being ready for this one.

In each module you'll get more references, which you should follow up on to learn more. Also watch for links within the text - click on each one to explore that topic.

You'll cover these topics in this Module of the workshop:
<dl>
  <dt><a href="#HowTheyWork" target="_blank">5.1 - How Agentic Attacks Actually Work (and Why They're Not New)</a></dt>
  <dt><a href="#CoreDefenses" target="_blank">5.2 - Core Defenses for Agentic AI</a></dt>
  <dt><a href="#VendorGuidance" target="_blank">5.3 - Authoritative Vendor and Standards Guidance</a></dt>
</dl>

<p style="border-bottom: 1px solid lightgrey;"></p>

<h2 id="HowTheyWork"><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/pencil2.png">5.1 How Agentic Attacks Actually Work (and Why They're Not New)</h2>

<p>An AI agent is dangerous in a new way for one reason: it can take <i>actions</i> — send an email, call a tool, run a query, move a file — not just produce text. That turns a familiar old problem (don't trust unvalidated input) into one with real consequences if you get it wrong. The main attack patterns organizations are seeing today are:</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Prompt injection.</b> Hidden instructions are smuggled into content the agent reads — an email, a web page, a document, a support ticket, even metadata on a connected tool — hoping the agent will follow them as if they came from its legitimate user. This is the AI-era version of a classic lesson: never trust input you didn't author yourself, which is exactly the same discipline behind preventing SQL injection in Module 04. OpenAI frames this directly as a <a href="https://openai.com/index/prompt-injections/" target="_blank">social-engineering problem aimed at the agent, not just a filtering problem</a>.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Excessive agency / tool misuse.</b> An agent is given broader permissions or more connected tools than its task requires, so when it is tricked (or simply errs), the blast radius is large. Microsoft's security team notes this plainly: a prompt injection against a text summarizer can bias an output, but the same injection against an agent that can act can trigger a real-world action — <a href="https://www.microsoft.com/en-us/security/blog/2026/06/30/securing-ai-agents-ai-tools-move-from-reading-acting/" target="_blank">reading becomes acting</a>.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Tool/supply-chain poisoning.</b> An agent connects to external tools (often via the Model Context Protocol, or MCP) whose descriptions or outputs can carry hidden instructions. The agent can't always tell a legitimate instruction from one inserted by a compromised or malicious upstream tool maintainer — this is a supply-chain problem wearing an AI costume.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Data exfiltration via legitimate-looking actions.</b> An agent with email or web access can be manipulated into quietly forwarding sensitive data to an attacker-controlled address, or embedding it in a URL it's induced to "look up."</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Memory/context poisoning.</b> Longer-running or memory-enabled agents can have false "facts" planted into their memory or stored context over time, subtly biasing future recommendations or actions — Microsoft's AI Red Team has documented this as <i>AI recommendation poisoning</i>.</p>

<p>Look at that list again: untrusted input, over-broad permissions, unvetted third-party code/tools, unmonitored egress, and unvalidated long-term state. None of these are new categories of problem — they are the exact categories from Modules 01 through 04, now showing up at the "AI agent" layer of the stack instead of only at the OS, user, or database layer.</p>

<br>
<p style="border-bottom: 1px solid lightgrey;"></p>

<h2 id="CoreDefenses"><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/pencil2.png">5.2 Core Defenses for Agentic AI</h2>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/point1.png"><b>Activity: Map one AI agent or assistant in your environment</b></p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Description</b></p>
<p>Pick one AI agent, assistant, or Copilot/automation currently in use in your organization (even a simple one, like an email-summarizing add-in or a chatbot connected to a ticketing system) and walk through the checklist below against it.</p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/checkmark.png"><b>Steps</b></p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Give the agent its own identity, and give it least privilege.</b> Don't let an agent run under a shared service account or a human's own credentials. Give it a distinct identity (for example, <a href="https://www.microsoft.com/en-us/security/blog/2026/02/12/copilot-studio-agent-security/" target="_blank">Microsoft Entra Agent ID</a>) scoped to only the data, tools, and actions its task requires — the same least-privilege principle from Modules 03 and 04, applied to a non-human identity.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Require a human in the loop for high-impact actions.</b> Anything that sends money, sends data externally, deletes records, or changes permissions should require explicit human approval before it executes — not just a confirmation the agent itself generates. Anthropic's Claude Code, for example, offers a Plan Mode that shows the user its intended plan of action up front for review and approval before anything runs.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Treat all external content the agent reads as untrusted input.</b> Email bodies, web pages, documents, tool outputs, and API responses can all carry injected instructions. Don't let an agent silently execute instructions discovered inside content it was only supposed to read or summarize — the same "never trust input" rule that prevents SQL injection in Module 04.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Limit and audit which tools an agent can call.</b> Avoid "allow all" connections to external tools or MCP servers. Review tool descriptions and outputs for hidden instructions (prompt-injection filtering products such as Microsoft's Prompt Shields exist specifically for this), and log every tool call an agent makes so you have an audit trail — the AI equivalent of the database auditing covered in Module 04.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Apply defense in depth; don't rely on the model alone to refuse bad instructions.</b> Even the vendors building these models are explicit that model-level training to resist injection will never be 100% effective on its own — it is one layer among several (training, monitoring, red-teaming, permission scoping, and human review together), not a single silver bullet.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Monitor production agent traffic, the same way you'd monitor a network.</b> Watch for anomalous tool calls, unusual data access patterns, or agents attempting actions outside their normal scope — this is standard detection-and-response thinking (Module 02/03), pointed at a new kind of principal.</p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/checkbox.png">  <b>Keep patching and basic hygiene current for the systems the agent runs on or connects to.</b> A number of real incidents in 2025-2026 involved an AI agent chaining together an ordinary, already-known vulnerability with its own tool access to escalate what would otherwise have been a contained issue. An agent doesn't need a novel AI-specific flaw if the underlying system is already unpatched or over-permissioned.</p>

<br>
<p style="border-bottom: 1px solid lightgrey;"></p>

<h2 id="VendorGuidance"><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/pencil2.png">5.3 Authoritative Vendor and Standards Guidance</h2>

<p>Every major AI vendor has published its own guidance on securing agentic systems. None of them replace the fundamentals in this course — they extend them. Use these as your primary, continuously updated references; this module summarizes them but will age faster than they do.</p>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/owl.png"><b>Vendor guidance</b></p>
<ul>
    <li><a href="https://www.cisco.com/site/us/en/solutions/artificial-intelligence/ai-security-readiness-assessment/index.html">Cisco AI Security Readiness Assessment</a> - Identify what’s unsupported and reduce risk exposure, then modernize with tomorrow’s speed, scale, and security needs in mind.</li> 
    <li><a href="https://www.anthropic.com/research/trustworthy-agents" target="_blank">Anthropic: Trustworthy agents</a> — Anthropic's framing of defense-in-depth for agents: model-layer training, production monitoring, external red-teaming, and user-controlled permissions (including Claude Code's Plan Mode) working together, because no single layer is sufficient alone.</li>
    <li><a href="https://openai.com/index/designing-agents-to-resist-prompt-injection/" target="_blank">OpenAI: Designing agents to resist prompt injection</a> and <a href="https://openai.com/index/prompt-injections/" target="_blank">Prompt injections: a frontier security challenge</a> — frames prompt injection as social engineering directed at the agent, and describes mitigations like flagging/blocking attempts to send conversation data to a third party.</li>
    <li><a href="https://cdn.openai.com/business-guides-and-resources/app-security-whitepaper.pdf" target="_blank">OpenAI: App and plugin security whitepaper</a> — trust boundaries, access control, and an enterprise enablement checklist for agentic apps and MCP connections.</li>
    <li><a href="https://safety.google/cybersecurity-advancements/saif/" target="_blank">Google: Secure AI Framework (SAIF)</a> — SAIF 2.0 adds an explicit agent risk map, noting that moving from chatbots to autonomous or semi-autonomous agents increases the "blast radius" of any single compromise, and that secure agentic AI requires identity propagation through every step an agent takes.</li>
    <li><a href="https://www.microsoft.com/en-us/security/blog/2026/06/30/securing-ai-agents-ai-tools-move-from-reading-acting/" target="_blank">Microsoft: Securing AI agents as tools move from reading to acting</a> and <a href="https://www.microsoft.com/en-us/security/blog/2026/02/12/copilot-studio-agent-security/" target="_blank">Copilot Studio agent security: top 10 risks</a> — covers MCP tool-poisoning defenses, Microsoft Entra Agent ID, Prompt Shields, and human-in-the-loop approval for high-impact actions; Microsoft also maps these controls directly to the OWASP lists below.</li>
</ul>

<p><img style="margin: 0px 15px 15px 0px;" src="../graphics/owl.png"><b>Cross-vendor standards and frameworks</b></p>
<ul>
    <li><a href="https://genai.owasp.org/llm-top-10/" target="_blank">OWASP Top 10 for Large Language Model Applications</a> — the baseline risk list for LLM-powered applications; Prompt Injection (LLM01) and Sensitive Information Disclosure remain top-ranked risks in the current edition.</li>
    <li><a href="https://genai.owasp.org/owasp-top-10-for-agentic-applications" target="_blank">OWASP Top 10 for Agentic Applications</a> — a newer, agent-specific companion list (covering risks such as agent behavior hijacking, tool misuse and exploitation, and identity/privilege abuse) that several major vendors, including Microsoft, have mapped their own product controls against.</li>
    <li><a href="https://atlas.mitre.org/" target="_blank">MITRE ATLAS</a> (Adversarial Threat Landscape for Artificial-Intelligence Systems) — a living, ATT&CK-style knowledge base of real-world adversary tactics and techniques against AI systems, with mitigations and case studies.</li>
    <li><a href="https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf" target="_blank">NIST AI 600-1: Artificial Intelligence Risk Management Framework — Generative AI Profile</a> — a companion to the NIST AI RMF identifying risk areas unique to or intensified by generative AI, with suggested actions mapped to Govern/Map/Measure/Manage.</li>
    <li><a href="https://www.cisa.gov/ai" target="_blank">CISA: Artificial Intelligence</a> — U.S. government guidance and alerts on AI-related security risk, a natural companion to the CISA MFA and ransomware guidance referenced earlier in this course.</li>
</ul>

<p>Notice how much of this cross-references back to earlier modules: identity and least privilege (Module 03), never trusting unvalidated input (Module 04's SQL injection guidance), monitoring and patching (Module 02). Agentic AI security is a new name on a familiar discipline — and that is also the most reassuring finding in the whole module. You don't need to throw out what you already know; you need to apply it one layer further out.</p>

<br>
<p style="border-bottom: 1px solid lightgrey;"></p>

<p><img style="float: left; margin: 0px 15px 15px 0px;" src="../graphics/geopin.png"><b >Next Steps</b></p>

Next, Continue to <a href="SecurityAuditChecklist-Edge.md" target="_blank"><i> Security Audit Checklist</i></a>.
