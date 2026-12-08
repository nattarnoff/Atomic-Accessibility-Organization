---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  :root {
    --color-white: #FEFEFE;
    --color-black: #333333;
    --color-background: hsl(262, 100%, 68%);
    --color-background-dark: hsl(262, 100%, 53%);
    --color-body: var(--color-white);
    --color-link: #05009c;
    --color-title: var(--color-white);
    --color-title-50: #04c7f8;
    --color-title-100: #32c1fa;
    --color-title-200: #32b0fe;
    --color-title-300: #60aaff;
    --color-title-400: #969696;
    --color-title-500: #696969;
    --color-primary: #005A9C;
    --color-primary-dark: #003d77;
    --color-secondary: #009a1f;
    --color-secondary-dark: #007715;
    --color-tertiary: #e88c14;
    --color-tertiary-dark: #bf6d00;
  }

  section {
    --bg-shift-x: 0px;
    --bg-shift-y: 0px;
    --bg-rotate: 0deg;
    position: relative;
    font-size: 18px;
    color: var(--color-black);
    background: var(--color-white);
    line-height: 1.4;
  }

  section::before {
    content: "";
    position: absolute;
    inset: 0;
    background-image: url("Designer-2.png");
    background-repeat: no-repeat;
    background-position: center center;
    background-size: cover;
    height: 110%;
    width: 110%;
    opacity: 0.2;
    transform: translate(var(--bg-shift-x), var(--bg-shift-y)) rotate(var(--bg-rotate));
    transform-origin: center center;
    z-index: 0;
    pointer-events: none;
  }

  section > * {
    position: relative;
    z-index: 1;
  }

  section p {
    font-size: 120%;
  }

  section h1 {
    font-size: 250%;
    color: var(--color-black);
  }

  section h2 {
    font-size: 224%;
    color: var(--color-black);
  }

  section h3 {
    font-size: 198%;
    color: var(--color-black);
  }

  section h4 {
    font-size: 172%;
    color: var(--color-black);
  }

  section a {
    color: var(--color-link);
    text-decoration: underline;
  }

  section p, section li, section blockquote {
    color: var(--color-black);
  }

  section blockquote {
    border-left: 4px solid var(--color-primary);
    background: #F7F7F7;
    padding: 0.5rem 1rem;
  }

  section.title {
    --bg-shift-x: -18px;
    --bg-shift-y: 12px;
    --bg-rotate: 2deg;
    background: linear-gradient(17deg, var(--color-background-dark), var(--color-background));
    color: var(--color-body);
  }

  section.title h1, section.title h2, section.title h3, section.title h4 {
    color: var(--color-title);
  }

  section.intro {
    --bg-shift-x: 26px;
    --bg-shift-y: -14px;
    --bg-rotate: -3deg;
    background: linear-gradient(32deg, var(--color-primary-dark), var(--color-primary));
    color: var(--color-body);
  }

  section.intro h1, section.intro h2, section.intro h3, section.intro h4 {
    color: var(--color-title);
  }

  section.intro p, section.intro li {
    color: var(--color-body);
  }

  section.intro img {
    float: right;
    width: auto;
    height: 80%;
    max-height: 600px;
    position: relative;
    top: -180px;
    margin: 10% 0 10% 24px;
    border-radius: 2.1em 0 4.2em 1.6em;
    border: 3px solid rgba(255,255,255,0.7);
  }

  section.section {
    --bg-shift-x: -12px;
    --bg-shift-y: 10px;
    --bg-rotate: 4deg;
    background: linear-gradient(22deg, var(--color-secondary-dark), var(--color-secondary));
    color: var(--color-body);
  }

  section.section h1, section.section h2, section.section h3, section.section h4 {
    color: var(--color-title);
  }

  section.section p, section.section li {
    color: var(--color-body);
  }

  section.content {
    --bg-shift-x: 18px;
    --bg-shift-y: -12px;
    --bg-rotate: -2deg;
    background: linear-gradient(18deg, #1d1d1d, var(--color-black));
    color: var(--color-body);
  }

  section.content h1, section.content h2, section.content h3, section.content h4 {
    color: var(--color-body);
  }

  section.content p, section.content li {
    color: var(--color-body);
  }

  section.content blockquote {
    color: var(--color-black);
    background: #F7F7F7;
    border-left: 4px solid var(--color-primary);
  }

  section.content blockquote p {
    color: var(--color-black);
    font-weight: bold;
    font-size: 140%;
    padding-right: .5em;
  }

  section.closing {
    --bg-shift-x: -10px;
    --bg-shift-y: 16px;
    --bg-rotate: 3deg;
    background: linear-gradient(27deg, var(--color-tertiary-dark), var(--color-tertiary));
    color: var(--color-body);
  }

  section.closing h1, section.closing h2, section.closing h3, section.closing h4 {
    color: var(--color-title);
  }

  section.closing p, section.closing li {
    color: var(--color-body);
  }

  section.qa {
    --bg-shift-x: 14px;
    --bg-shift-y: -8px;
    --bg-rotate: -4deg;
    background: linear-gradient(12deg, var(--color-background-dark), var(--color-background));
    color: var(--color-body);
  }

  section.qa h1, section.qa h2, section.qa h3, section.qa h4 {
    color: var(--color-title);
  }

  section.qa p, section.qa li {
    color: var(--color-body);
  }
---

<!-- _class: title -->

# Beyond the Delay

## Building Sustainable Accessibility with Hub-and-Spoke

### Nat Tarnoff

### Principal Accessibility Consultant
### Level Access
### W3C Accessibility Guidelines Working Group

---

<!-- _class: intro -->

## Intro

### Nat Tarnoff

- Principal Accessibility Consultant
- Level Access
- W3C Accessibility Guidelines Working Group

!['Nat Tarnoff, Principal Accessibility Consultant at Level Access'](NatTarnoffHS02.jpg)

---

<!-- _class: section -->

## Agenda

Today we will cover:

- Context and challenge
- Why centralized remediation fails at scale
- The hub-and-spoke model
- A practical 12-month transition plan
- Why this approach is more sustainable beyond compliance

---

<!-- _class: content -->

## The Delay Is Not the Story

- **April 20, 2026**: DOJ issues Interim Final Rule
- **Large entities**: April 26, 2027
- **Small entities**: April 26, 2028
- **Standard unchanged**: WCAG 2.1 Level AA
- **Existing Title II obligations remain in effect**

> The delay changes the timeline, not the underlying problem.

---

<!-- _class: content -->

## Why Centralized Fails at Scale

**One team. One audit. One backlog. One bottleneck.**

- Burnout: accessibility specialists are overloaded
- Fragility: key-person dependency creates program risk
- Inconsistency: different teams interpret standards differently
- Maintenance gap: you finish the audit, then what?

---

<!-- _class: content -->

## The Bottleneck by the Numbers

- Average government website: 5,000+ pages
- Typical accessibility team: 1–3 people
- Average remediation rate: 50–100 pages/month
- At that pace: 5,000 pages can take 5–10 years

> The model is structurally misaligned with the work.

---

<!-- _class: section -->

## Introducing the Hub-and-Spoke Model

![Diagram of a star with a central circle, 5 arms, and circles at the end of each arm](Hub.svg)

**The Hub: Central accessibility team**

- Governance, standards, tooling, training, escalation
- Enables the organization instead of doing everything itself

**The Spokes: Embedded champions in each department**

- Implement, test, and maintain accessibility locally
- Create a first line of defense for day-to-day work

**Shift from “doing accessibility to the organization” to “building accessibility with the organization.”**

---

<!-- _class: content -->

# Atomic Hub & Spoke Model

<img alt="Periodic table" src="periodic-table-of-elements-scaled.webp" />

---

<!-- _class: content -->

## How Does the Atom Apply?

![Diagram of an atom showing protons and neutrons in the nucleus and electrons on orbital rings](Atom_Diagram.svg)

- Hub and spoke is more than a simple model.
- Atoms are made of protons, neutrons, and electrons.
- Those particles are made of smaller building blocks.
- This lets us describe the roles and responsibilities more precisely.

---

<!-- _class: content -->

## What the Hub Owns

- Standards and governance
- Training curriculum and role-based education
- Self-service tooling and templates
- Audit methods and reporting frameworks
- Escalation support for complex cases
- Procurement requirements and vendor accountability
- Metrics and executive reporting

---

<!-- _class: content -->

## Protons Work in the Hub

![Hydrogen atom with one proton and one electron.](hydrogen.png)

**You are a proton.**

- You bring the positive energy and the combination of building blocks required to execute accessibility.
- Your role is to define policy, methods, and accountability strategies.
- You train, support, test, and answer questions.

*Protons build the nucleus from the collection of tools and knowledge available.*

---

<!-- _class: content -->

## Neutrons Are Knowledge & Process

![Helium as displayed in the periodic table. Atomic number 2, weight of 4.0026, abbreviation 'He'](helium.png)

### In writing and available to others

- Neutrons are the policies, guardrails, and methodologies implemented.
- These are stable and neutral because they define what “done” means.
- Neutrons beyond personal expertise should be documented in the company intranet.

---

<!-- _class: content -->

## What the Spokes Own

- Day-to-day accessibility in their department
- Pre-publish checks and routine audits
- Local vendor and CMS oversight
- First-line remediation of issues
- Feedback to the hub on recurring patterns and blockers
- Peer support and informal mentoring

---

<!-- _class: content -->

## Electrons Are the Spoke People

![Hydrogen atom with one proton and one electron.](Hydrogen_Atom.svg)

- Electrons are the groups and individuals who will execute the decisions of the nucleus.
- Most electrons need support to achieve “done.”
- Electrons move among workstreams and can create instability when they leave.
- A good electron is one who puts accessibility practices into daily work.

**Keep skilled electrons incentivized to stay, or make them protons.**

---

<!-- _class: section -->

## The Extra Year as a Build Phase

- Months 1–3: Assess and architect
- Months 4–6: Train and pilot
- Months 7–9: Expand and iterate
- Months 10–12: Deploy and transition

---

<!-- _class: content -->

### Phase 1: Assess & Architect (Months 1–3)

- Inventory digital properties and content volume
- Map organizational structure to potential spokes
- Identify spoke candidates based on motivation and trust
- Establish governance, authority, and scope
- Define policy and procurement standards
- Run a baseline audit to understand current risk

---

<!-- _class: content -->

### Phase 2: Train & Pilot (Months 4–6)

- Develop role-specific training for content, design, and engineering teams
- Select 2–3 departments for a pilot
- Train the first cohort of champions
- Test real workflows and publish processes
- Collect structured feedback weekly

---

<!-- _class: content -->

### Phase 3: Expand & Iterate (Months 7–9)

- Refine training using pilot findings
- Roll out across remaining departments
- Build self-service tooling and templates
- Establish metrics and accountability dashboards
- Create a community of practice for shared learning

---

<!-- _class: content -->

### Phase 4: Deploy & Transition (Months 10–12)

- Full organizational deployment
- Hub shifts from “doing” to “enabling”
- Executive metrics dashboard is live
- Compliance preparation begins from a stronger position
- Sustainability plan is active beyond the deadline

---

<!-- _class: content -->

## Building Complex Atoms

![Lawrencium as shown in the periodic table. It is the heaviest element at number 103 and a weight of 262. Its abbreviation is Lr](lawrencium.png)

- A single proton and electron can only support a few small or one larger project.
- To be efficient and stay ahead of risk, aim for one proton and one electron per project or workstream.
- Each team needs a primary accessibility contact who knows where to go for support.

---

<!-- _class: section -->

## Sustainability Beyond Compliance

- WCAG continues to evolve beyond 2.1
- The model absorbs change without restructuring the organization
- Spokes adapt locally while the hub updates governance centrally
- Disabled users get continuous improvement, not just audit-day fixes
- Culture shifts from “what did we fix?” to “how do we build it right?”

---

<!-- _class: closing -->

## The People-First Case

- Accessibility is about people, not just compliance.
- Disabled constituents rely on government services daily.
- Benefits access, transit information, court filings, and emergency alerts all depend on accessibility.
- A centralized model delivers episodic attention.
- A hub-and-spoke model creates continuous, distributed accountability.

---

<!-- _class: content -->

## A Real-World Example

> 97% fewer critical findings in six months

- Improved accessibility across 15 websites
- Required Level Access training for content managers to sustain the work
- Raised the average accessibility score from 78% to 87%

[![QR code to Level Access's article on the New Mexico Department of Cultural Affairs](QR.png)](https://www.levelaccess.com/resources/how-the-new-mexico-dca-cut-critical-accessibility-findings-by-97/)

---

<!-- _class: qa -->

## Questions

Thank you.

- What barriers are slowing adoption in your organization?
- Where could a spoke model fit best?
- What needs to be true for the hub to be effective?

---

<!-- _class: closing -->

# Thank You!

## Nat Tarnoff

**Principal Accessibility Consultant**
**Level Access**
**W3C Accessibility Guidelines Working Group**
**nat.tarnoff@levelaccess.com**

!['Nat Tarnoff's dog, Graham, smiling and shaking hands'](graham.jpg)
