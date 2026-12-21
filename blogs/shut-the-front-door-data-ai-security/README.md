# The Front Door Isn't the Only Door Anymore

#### Buck Woody

I've been teaching a security workshop called ["Shut the Front Door"](../../courses/shut-the-front-door/README.md) for a while now, co-written with David Seis. It started as a simple idea: most breaches don't come from some brilliant, novel attack. They come in through the front door, because someone left it unlocked. A user clicked a link they shouldn't have. A device still had its default password. A system went three months without a patch. The workshop exists to fix exactly that - the boring, common, completely preventable stuff.

I just finished a significant update to the course, and I want to explain why, because the "why" matters more than the changelog.

## The front line is tired, and attackers know it

Here's the paragraph I added to the top of the course README, because it's the thesis for everything in it:

> Businesses require secure systems at the edge of their networks, and the front-lines of this area is the end-user. However, many end-users are so busy with their daily work that they do not take the proper steps to behave in a secure fashion with computing assets. Attackers who get past that edge are usually headed for the data layer and, increasingly, for any AI agents connected to organizational systems. This course provides the technical professionals tasked with securing the organization from viri, malware, ransomware, database compromise, and AI agentic attacks a way to brief users on proper security behaviors, and gives them a checklist and a set of tools to check each system, database, and AI agent to maintain that posture.

Every clause in there is doing work, so let me pull it apart.

**"The front-lines of this area is the end-user."** Not the firewall. Not the antivirus. Not the SOC. The end-user, at a keyboard, trying to get their actual job done before lunch. They are not lazy or careless - they're just busy, and security is rarely their job. That's not a character flaw to fix with a stern memo; it's a design constraint you brief for and build tooling around. That's Modules 01 through 03 of the course: what the common breach vectors actually look like, what free and built-in tools exist to catch them, and how to turn all of that into a habit instead of a one-time lecture.

**"Attackers who get past that edge are usually headed for the data layer."** This is the part I think gets under-taught. A compromised laptop is a means to an end. The end is almost always the database - customer records, payment data, credentials, the stuff that's actually worth money or worth selling. If your security program stops at "the user didn't click the bad link," you've protected the door but left the safe unlocked. That's why this update adds an entire new module on hardening Microsoft SQL Server, Azure SQL, and PostgreSQL - the two data platforms most of you are actually running - with direct links to Microsoft Learn, the official PostgreSQL documentation, and the CIS benchmarks for both.

**"And, increasingly, for any AI agents connected to organizational systems."** This is the newest wrinkle, and the one I get the most questions about. Over the last year, "AI agent" went from a lab curiosity to something that reads your email, files your tickets, queries your database, and sometimes acts on what it finds - all without a human clicking "send." That's a new kind of principal on your network, with its own credentials and its own blast radius if it's tricked. So the course now has a module on that too.

## The reassuring part: it's not a new discipline

Here's the thing that surprised me least, once I'd done the research for the AI module: the defenses are the same defenses. Prompt injection - where an attacker hides instructions inside an email or web page, hoping your AI agent will follow them - is SQL injection wearing a different costume. The fix is the same instinct: never trust input you didn't author yourself, and never let unvalidated data get treated as a command. Giving an AI agent its own scoped identity with least-privilege access is the same principle as not running your database as `sa` or PostgreSQL's superuser. Requiring a human to approve anything high-impact before it executes is the same judgment call as reviewing a backup restore from an unverified source.

I went looking for the most current, most authoritative guidance I could find before writing this module, and the pattern held up everywhere: Anthropic's own write-up on trustworthy agents, OpenAI's guidance on designing agents resistant to prompt injection, Google's Secure AI Framework, and Microsoft's work hardening Copilot Studio all converge on the same handful of ideas - least privilege, defense in depth, human review for consequential actions, and treating anything an agent reads as untrusted until proven otherwise. OWASP has even published a dedicated Top 10 for Agentic Applications now, alongside its existing Top 10 for LLM Applications, and MITRE ATLAS and NIST's Generative AI Profile round out the standards side. I linked all of it directly in the course rather than paraphrasing it into obsolescence, because this space moves fast and I'd rather you read the source.

## What's actually in the update

If you've taken the course before, here's what changed:

- **Modules 00-03** are refreshed for Windows 11, and I pulled the Microsoft Assessment and Planning (MAP) Toolkit entirely - Microsoft retired it years ago - in favor of Azure Migrate and Defender Vulnerability Management. Password and MFA guidance now points to NIST's current SP 800-63B-4 and CISA's phishing-resistant MFA guidance, instead of advice that was already aging when I first wrote it.
- **Module 04: Securing the Data Layer** is brand new - hardening checklists for SQL Server/Azure SQL and PostgreSQL side by side, so you can see how much of the discipline (least privilege, encryption at rest and in transit, parameterized queries, patch on a schedule) is identical no matter which platform you run.
- **Module 05: Securing Against AI Agentic Attacks** is also new, and ends with the same message that opened this post: most of what makes an AI agent exploitable is a familiar weakness, just one layer further out than you're used to defending.
- The **Security Audit Checklist** at the end of the course now has two new sections to match - Data Layer Security and AI Agentic Security - so the "walk the checklist" habit from the earlier modules extends to your databases and your agents, not just your workstations.

If you're the person in your organization who gets handed "go make sure we're not the next headline," this is meant to be the thing you actually use - not a slide deck that gets read once and filed away, but a checklist you run on a recurring schedule, same as a fire drill. The front door still matters. It's just not the only door anymore.

You can start the course here: [Shut the Front Door](../../courses/shut-the-front-door/README.md).
