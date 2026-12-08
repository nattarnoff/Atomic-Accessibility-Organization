---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  /* ------------------------------------------------------------------
     Palette — single source of truth.
     Gradient stops darkened so white text passes WCAG AA (4.5:1) on
     every slide type, including the lightest stop of each gradient.
     ------------------------------------------------------------------ */
  :root {
    --color-white: #FEFEFE;
    --color-black: #333333;
    --color-background: #6826d9;        /* purple — 7.3:1 with white */
    --color-background-dark: #451698;   /* 11.4:1 */
    --color-body: var(--color-white);
    --color-link: #05009c;              /* only for light backgrounds */
    --color-link-on-dark: var(--color-white);
    --color-title: var(--color-white);
    --color-title-50: #04c7f8;
    --color-title-100: #32c1fa;
    --color-title-200: #32b0fe;
    --color-title-300: #60aaff;
    --color-title-400: #969696;
    --color-title-500: #696969;
    --color-primary: #005A9C;           /* 7.1:1 */
    --color-primary-dark: #003d77;
    --color-secondary: #007a1a;         /* green — 5.5:1 (was 3.7:1) */
    --color-secondary-dark: #005212;
    --color-tertiary: #a65300;          /* orange — 5.4:1 (was 2.5:1) */
    --color-tertiary-dark: #7a3d00;
    --color-callout-bg: #F7F7F7;

    /* Layout tokens (Marp 16:9 slide = 1280 x 720) */
    --slide-pad-x: 70px;
    --media-width: 38%;
  }

  /* ------------------------------------------------------------------
     Base slide
     ------------------------------------------------------------------ */
  section {
    --bg-shift-x: 0px;
    --bg-shift-y: 0px;
    --bg-rotate: 0deg;
    position: relative;
    overflow: hidden;
    font-size: 22px;                    /* base; body text renders at 26.4px */
    line-height: 1.35;
    color: var(--color-black);
    background: var(--color-white);
    padding: 60px var(--slide-pad-x);
    justify-content: center;            /* Marp default theme is a flex column */
  }

  /* Watermark — centred and slightly oversized so rotation never shows edges */
  section::before {
    content: "";
    display: block;                     /* default theme sets display:table, which ignores inset */
    position: absolute;
    inset: -5%;
    background-image: url("Designer-2.png");
    background-repeat: no-repeat;
    background-position: center center;
    background-size: cover;
    opacity: 0.1;
    transform: translate(var(--bg-shift-x), var(--bg-shift-y)) rotate(var(--bg-rotate));
    transform-origin: center center;
    z-index: 0;
    pointer-events: none;
  }

  section > * {
    position: relative;
    z-index: 1;
  }

  /* ------------------------------------------------------------------
     Typography (scale from slide-design.md)
     ------------------------------------------------------------------ */
  section h1 { font-size: 250%; margin: 0 0 .3em; }
  section h2 { font-size: 224%; margin: 0 0 .4em; line-height: 1.15; }
  section h3 { font-size: 198%; margin: .2em 0 .3em; }
  section h4 { font-size: 172%; }
  section h1, section h2, section h3, section h4 { color: var(--color-black); }

  /* Paragraphs AND list items both at 120% — previously lists were smaller */
  section p,
  section li {
    font-size: 120%;
    color: var(--color-black);
  }
  section p { margin: .4em 0; }
  section ul, section ol { margin: .3em 0 .5em; padding-left: 1.2em; }
  section li { margin: .25em 0; }
  section li > p, section blockquote p { font-size: inherit; }

  section a {
    color: var(--color-link);
    text-decoration: underline;
    text-underline-offset: .15em;
  }

  /* Callout / key takeaway */
  section blockquote {
    margin: .8em 0 0;
    padding: .5em 1em;
    border-left: 6px solid var(--color-primary);
    background: var(--color-callout-bg);
    color: var(--color-black);
  }
  section blockquote p {
    margin: 0;
    font-size: 130%;
    font-weight: 700;
    color: var(--color-black);
  }

  /* ------------------------------------------------------------------
     Images: text left, media right.
     Marp's section is a flex column, so `float` is ignored — that is why
     images were stacking under the text and pushing it off the slide.
     The image paragraph is lifted out of the flow and pinned to the
     right; the text keeps its natural reading order on the left.
     ------------------------------------------------------------------ */
  section:has(> p img):not(.feature) > *:not(p:has(img)) {
    margin-right: calc(var(--media-width) + 40px);
  }

  section:not(.feature) > p:has(img) {
    position: absolute;
    top: 10%;
    bottom: 10%;                         /* 80% of slide height, even margins */
    right: var(--slide-pad-x);
    width: var(--media-width);
    margin: 0;
    display: flex;
    align-items: center;
    justify-content: flex-end;
  }

  section:not(.feature) > p:has(img) img {
    display: block;
    width: auto;
    height: auto;
    max-width: 100%;
    max-height: 100%;
    min-width: 60%;                      /* small element tiles scale up a little */
    object-fit: contain;
  }

  /* Photos get the cropped portrait treatment, varied em radii */
  section img[src$=".jpg"] {
    border-radius: 2.1em 0 4.2em 1.6em;
    border: 3px solid rgba(254, 254, 254, .7);
  }
  section.qa h3 { margin-top: .9em; }
  section.qa img[src$=".jpg"] {
    border-radius: 0 3.4em 1.4em 2.6em;
  }

  /* Diagrams drawn for a light background sit on a white card */
  section img[src="Atom_Diagram.svg"],
  section img[src="Hub.svg"] {
    background: var(--color-white);
    padding: 1em;
    border-radius: 1.4em .4em 1.4em .4em;
    box-sizing: border-box;
  }

  /* Feature slide: one large image below the heading, centred */
  section.feature > p:has(img) {
    margin: 0;
    text-align: center;
  }
  section.feature img {
    max-width: 100%;
    max-height: 520px;
    border-radius: .6em;
  }

  /* ------------------------------------------------------------------
     Slide types
     ------------------------------------------------------------------ */
  /* Light text on every coloured slide type */
  section.title :where(h1, h2, h3, h4, p, li),
  section.intro :where(h1, h2, h3, h4, p, li),
  section.section :where(h1, h2, h3, h4, p, li),
  section.content :where(h1, h2, h3, h4, p, li),
  section.closing :where(h1, h2, h3, h4, p, li),
  section.qa :where(h1, h2, h3, h4, p, li) {
    color: var(--color-title);
  }
  section.title a,
  section.intro a,
  section.section a,
  section.content a,
  section.closing a,
  section.qa a {
    color: var(--color-link-on-dark);
  }
  /* Callouts keep dark text on their light card on every slide type */
  section blockquote, section blockquote p { color: var(--color-black) !important; }

  section.title {
    --bg-shift-x: -18px; --bg-shift-y: 12px; --bg-rotate: 2deg;
    background: var(--color-background);
    background: linear-gradient(17deg, var(--color-background-dark), var(--color-background));
  }
  section.title h1 { font-size: 300%; margin-bottom: .1em; }
  section.title h2 { font-size: 160%; font-weight: 600; margin-bottom: 1.4em; }
  section.title h3 { font-size: 140%; margin-bottom: .2em; }
  section.title p  { font-size: 110%; margin: .1em 0; }

  section.section {
    --bg-shift-x: -12px; --bg-shift-y: 10px; --bg-rotate: 4deg;
    background: var(--color-secondary);
    background: linear-gradient(22deg, var(--color-secondary-dark), var(--color-secondary));
  }
  section.section blockquote { border-left-color: var(--color-secondary); }

  section.content {
    --bg-shift-x: 18px; --bg-shift-y: -12px; --bg-rotate: -2deg;
    background: var(--color-black);
    background: linear-gradient(18deg, #1d1d1d, var(--color-black));
  }

  section.closing {
    --bg-shift-x: -10px; --bg-shift-y: 16px; --bg-rotate: 3deg;
    background: var(--color-tertiary);
    background: linear-gradient(27deg, var(--color-tertiary-dark), var(--color-tertiary));
  }
  section.closing blockquote { border-left-color: var(--color-tertiary); }

  section.qa {
    --bg-shift-x: 14px; --bg-shift-y: -8px; --bg-rotate: -4deg;
    background: var(--color-background);
    background: linear-gradient(12deg, var(--color-background-dark), var(--color-background));
  }

  /* Statement slide: one big line, used for a section-break moment */
  section.statement h2 {
    font-size: 260%;
    line-height: 1.2;
  }

  /* ------------------------------------------------------------------
     Periodic table (real table, coloured by block via row/column
     position — no extra markup needed in the Markdown)
     ------------------------------------------------------------------ */
  section.periodic h2 { margin-bottom: .15em; }
  section.periodic > p { margin: 0 0 .5em; font-size: 110%; }
  section.periodic table {
    display: table;
    width: auto;
    margin: 0 auto;
    border-collapse: separate;
    border-spacing: 4px;
    background: transparent;
    font-size: 18px;
  }
  section.periodic tr { background: transparent !important; border: 0; }
  section.periodic th,
  section.periodic td {
    width: 50px;
    height: 36px;
    padding: 0;
    border: 0;
    border-radius: 4px;
    background: transparent;
    text-align: center;
    vertical-align: middle;
    font-weight: 700;
    color: var(--color-black);
  }
  section.periodic thead th {
    height: 18px;
    font-size: 13px;
    font-weight: 400;
    color: var(--color-white);
  }
  section.periodic tbody td:first-child {
    width: 64px;
    font-size: 13px;
    font-weight: 400;
    text-align: right;
    padding-right: 8px;
    color: var(--color-white);
  }
  /* s-block (groups 1–2) */
  section.periodic tbody tr:nth-child(-n+7) td:is(:nth-child(2), :nth-child(3)):not(:empty) { background: #F4B0A8; }
  /* d-block (groups 3–12, periods 4–7) */
  section.periodic tbody tr:nth-child(n+4):nth-child(-n+7) td:nth-child(n+4):nth-child(-n+13) { background: #A9C8F0; }
  /* p-block (groups 13–17) */
  section.periodic tbody tr:nth-child(n+2):nth-child(-n+7) td:nth-child(n+14):nth-child(-n+18) { background: #F6D98B; }
  /* noble gases (group 18) */
  section.periodic tbody tr:nth-child(-n+7) td:nth-child(19) { background: #C9B8F2; }
  /* f-block: lanthanide & actinide rows plus their placeholders */
  section.periodic tbody tr:nth-child(n+8) td:not(:first-child):not(:empty),
  section.periodic tbody tr:is(:nth-child(6), :nth-child(7)) td:nth-child(4) { background: #A8DDB5; }
  section.periodic tbody tr:is(:nth-child(6), :nth-child(7)) td:nth-child(4) { font-size: 12px; }
  /* The three elements used in this talk: H, He, Lr */
  section.periodic tbody tr:nth-child(1) td:is(:nth-child(2), :nth-child(19)),
  section.periodic tbody tr:nth-child(9) td:nth-child(18) {
    background: var(--color-white);
    outline: 4px solid var(--color-title-50);
    outline-offset: 2px;
    font-size: 22px;
  }

  /* QR code with a printed URL underneath */
  section:not(.feature) > p:has(img[src^="pexels-"]) {
    flex-direction: column;
    justify-content: center;
    align-items: flex-end;
    gap: .4em;
    font-size: 70%;
  }
  section p:has(img[src^="pexels-"]) img { min-width: 100%; }

  section:not(.feature) > p:has(img[src="QR.png"]) {
    flex-direction: column;
    justify-content: center;
    align-items: flex-end;
    gap: .5em;
  }
  section p:has(img[src="QR.png"]) img { min-width: 0; max-height: 340px; }
  section p:has(img[src="QR.png"]) a {
    font-size: 70%;
    text-align: right;
    overflow-wrap: anywhere;
  }

  /* ------------------------------------------------------------------
     Timeline slide (horizontal 4-step build plan)
     ------------------------------------------------------------------ */
  section.timeline ol {
    list-style: none;
    padding: 0;
    margin: .8em 0 0;
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 28px;
    counter-reset: phase;
    position: relative;
  }
  section.timeline ol::before {
    content: "";
    position: absolute;
    left: 24px;
    right: 24px;
    top: 22px;
    height: 4px;
    background: linear-gradient(90deg, var(--color-title-50), var(--color-title-300));
  }
  section.timeline ol > li {
    counter-increment: phase;
    position: relative;
    margin: 0;
    padding-top: 66px;
    font-size: 115%;
    line-height: 1.3;
  }
  section.timeline ol > li::before {
    content: counter(phase);
    position: absolute;
    top: 0;
    left: 0;
    width: 48px;
    height: 48px;
    border-radius: 50%;
    background: var(--color-title-50);
    color: var(--color-black);
    font-weight: 700;
    display: grid;
    place-items: center;
  }
  section.timeline ol > li > strong { display: block; font-size: 112%; }
  section.timeline ol > li > br { display: none; }
  section.timeline ol > li > em {
    display: block;
    font-style: normal;
    color: var(--color-title-100);
    margin-bottom: .3em;
  }
  section.timeline ol li li { font-size: 85%; margin: .2em 0; }
  section.timeline ol ul { padding-left: 1.1em; margin: 0; }

  /* Draft badge (uses Marp's header directive) */
  section.draft header {
    top: 22px;
    left: var(--slide-pad-x);
    padding: .2em .7em;
    border-radius: .3em;
    background: #F6D98B;
    color: var(--color-black);
    font-size: 15px;
    font-weight: 700;
    letter-spacing: .04em;
  }

  /* Page number readable on every background */
  section::after {
    color: var(--color-white);
    font-size: 70%;
    opacity: .85;
  }
---

<!-- _class: title -->
<!-- _paginate: skip -->

# Beyond the Delay

## Building Sustainable Accessibility with Hub-and-Spoke

### Nat Tarnoff

Principal Accessibility Consultant, Level Access
W3C Accessibility Guidelines Working Group

![Nat Tarnoff, Principal Accessibility Consultant at Level Access](NatTarnoffHS02.jpg)

---

<!-- _class: section -->

## Agenda

Today we will cover:

- Context and challenge
- Why centralized remediation fails at scale
- The hub-and-spoke model
- A practical 12-month transition plan
- Why this approach is more sustainable beyond compliance

![A dirt trail running along a grassy mountain ridge to a small group of people at the summit, with layered mountain ranges in golden light beyond](pexels-quang-nguyen-vinh-222549-2132096.jpg)
Photo: Quang Nguyen Vinh / Pexels

---

<!-- _class: content -->

## The Delay Is Not the Story

- **April 20, 2026**: DOJ issues Interim Final Rule
- **Large entities**: April 26, 2027
- **Small entities**: April 26, 2028
- **Standard unchanged**: WCAG 2.1 Level AA
- **Existing Title II obligations remain in effect**

> The delay changes the timeline, not the underlying problem.

![Timeline from 2026 to 2028: compliance deadlines shift one year later, while the WCAG 2.1 AA target stays the same](delay-timeline.svg)

---

<!-- _class: content -->

## Why Centralized Fails at Scale

> One team. One audit. One backlog. One bottleneck.

- **Burnout:** accessibility specialists are overloaded
- **Fragility:** key-person dependency creates program risk
- **Inconsistency:** different teams interpret standards differently
- **Maintenance gap:** you finish the audit, then what?

![Requests from many teams pile into a funnel that narrows to a single accessibility specialist, with only a trickle of work coming out](centralized-funnel.svg)

---

<!-- _class: content -->

## The Bottleneck by the Numbers

- **Average government website:** 5,000+ pages
- **Typical accessibility team:** 1–3 people
- **Average remediation rate:** 50–100 pages/month
- **At that pace:** 5,000 pages can take 5–10 years

> The model is structurally misaligned with the work.

![5,000 pages shown as 50 tiles of 100 pages each; one highlighted tile is a single month of work, so a team of 1–3 people faces 50–100 months](bottleneck-pages.svg)

<!-- Speaker Note: My hometown of Sun Prairie has about 40,000 residents and 7,859 pages, documents, and PDFs on their site -->

---

<!-- _class: section -->

## Introducing the Hub-and-Spoke Model

**The Hub: Central accessibility team**

- Governance, standards, tooling, training, escalation
- Enables the organization instead of doing everything itself

**The Spokes: Embedded champions in each department**

- Implement, test, and maintain accessibility locally
- First line of defense for day-to-day work

![Diagram of a star with a central circle, 5 arms, and circles at the end of each arm](Hub.svg)

---

<!-- _class: section statement -->

## Shift from <br /> “doing accessibility *to* the organization” to “building accessibility *with* the organization.”

---

<!-- _class: content periodic -->

## Atomic Hub & Spoke Model

Every accessibility program is built from the same particles. We'll use three: **Hydrogen (H)**, **Helium (He)**, and **Lawrencium (Lr)**.

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | H | | | | | | | | | | | | | | | | | He |
| 2 | Li | Be | | | | | | | | | | | B | C | N | O | F | Ne |
| 3 | Na | Mg | | | | | | | | | | | Al | Si | P | S | Cl | Ar |
| 4 | K | Ca | Sc | Ti | V | Cr | Mn | Fe | Co | Ni | Cu | Zn | Ga | Ge | As | Se | Br | Kr |
| 5 | Rb | Sr | Y | Zr | Nb | Mo | Tc | Ru | Rh | Pd | Ag | Cd | In | Sn | Sb | Te | I | Xe |
| 6 | Cs | Ba | La–Lu | Hf | Ta | W | Re | Os | Ir | Pt | Au | Hg | Tl | Pb | Bi | Po | At | Rn |
| 7 | Fr | Ra | Ac–Lr | Rf | Db | Sg | Bh | Hs | Mt | Ds | Rg | Cn | Nh | Fl | Mc | Lv | Ts | Og |
| La–Lu | | | La | Ce | Pr | Nd | Pm | Sm | Eu | Gd | Tb | Dy | Ho | Er | Tm | Yb | Lu | |
| Ac–Lr | | | Ac | Th | Pa | U | Np | Pu | Am | Cm | Bk | Cf | Es | Fm | Md | No | Lr | |

---

<!-- _class: content -->

## How Does the Atom Apply?

- Hub and spoke is more than a simple model.
- Atoms are made of protons, neutrons, and electrons.
- Those particles are made of smaller building blocks.
- This lets us describe the roles and responsibilities more precisely.

![Diagram of an atom showing protons and neutrons in the nucleus and electrons on orbital rings](Atom_Diagram.svg)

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

![An atomic nucleus: a tight cluster of protons and neutrons, with no electrons](nucleus.svg)

---

<!-- _class: content -->

## Protons Work in the Hub

**You are a proton.**

- You bring the positive energy and the building blocks required to execute accessibility.
- You define policy, methods, and accountability strategies.
- You train, support, test, and answer questions.

> Protons build the nucleus from the tools and knowledge available.

![Hydrogen as displayed in the periodic table. Atomic number 1, weight of 1.0079, abbreviation 'H'](hydrogen.svg)

---

<!-- _class: content -->

## Neutrons Are Knowledge & Process

**In writing and available to others**

- Neutrons are the policies, guardrails, and methodologies implemented.
- They are stable and neutral because they define what “done” means.
- Neutrons beyond personal expertise should be documented on the company intranet.

![Helium as displayed in the periodic table. Atomic number 2, weight of 4.0026, abbreviation 'He'](helium.svg)

---

<!-- _class: content -->

## What the Spokes Own

- Day-to-day accessibility in their department
- Pre-publish checks and routine audits
- Local vendor and CMS oversight
- First-line remediation of issues
- Feedback to the hub on recurring patterns and blockers
- Peer support and informal mentoring

![Electrons travelling on three orbital rings around an empty center, with no nucleus](electrons.svg)

---

<!-- _class: content -->

## Electrons Are the Spoke People

- Electrons execute the decisions of the nucleus.
- Most electrons need support to achieve “done.”
- Electrons move among workstreams and create instability when they leave.
- A good electron puts accessibility practices into daily work.

> Keep skilled electrons incentivized to stay, or make them protons.

![Hydrogen atom with one proton and one electron.](Hydrogen_Atom-dark.svg)

---

<!-- _class: content timeline -->

## The Extra Year as a Build Phase

1. **Assess & Architect**
   *Months 1–3*
   - Inventory properties
   - Map & recruit spokes
   - Set governance
   - Baseline audit
2. **Train & Pilot**
   *Months 4–6*
   - Role-based training
   - Pilot with 2–3 departments
   - Weekly feedback
3. **Expand & Iterate**
   *Months 7–9*
   - Refine from the pilot
   - Roll out to all departments
   - Self-service tools & metrics
4. **Deploy & Transition**
   *Months 10–12*
   - Full deployment
   - Hub shifts to enabling
   - Executive dashboard live

<!--
Speaker notes (full phase detail):

Phase 1, Assess & Architect (Months 1-3): inventory digital properties and content volume; map organizational structure to potential spokes; identify spoke candidates based on motivation and trust; establish governance, authority, and scope; define policy and procurement standards; run a baseline audit to understand current risk.

Phase 2, Train & Pilot (Months 4-6): develop role-specific training for content, design, and engineering teams; select 2-3 departments for a pilot; train the first cohort of champions; test real workflows and publish processes; collect structured feedback weekly.

Phase 3, Expand & Iterate (Months 7-9): refine training using pilot findings; roll out across remaining departments; build self-service tooling and templates; establish metrics and accountability dashboards; create a community of practice for shared learning.

Phase 4, Deploy & Transition (Months 10-12): full organizational deployment; hub shifts from doing to enabling; executive metrics dashboard is live; compliance preparation begins from a stronger position; sustainability plan is active beyond the deadline.
-->

---

<!-- _class: content -->

## Building Complex Atoms & Molecules

- A single proton and electron can only support a few small projects or one large one.
- To be efficient and stay ahead of risk, aim for one proton and one electron per project or workstream.
- Each team needs a primary accessibility contact who knows where to go for support.

![Lawrencium as shown in the periodic table. It is the heaviest element at number 103 and a weight of 266. Its abbreviation is Lr](lawrencium.svg)

---

<!-- _class: section -->

## Sustainability Beyond Compliance

- WCAG continues to evolve beyond 2.1
- The model absorbs change without restructuring the organization
- Spokes adapt locally while the hub updates governance centrally
- Disabled users get continuous improvement, not just audit-day fixes
- Culture shifts from “what did we fix?” to “how do we build it right?”

![Illustrative badge reading W3C WAI, WCAG 3.0, Working Draft (not an official W3C logo)](wcag3-draft-badge.svg)

---

<!-- _class: closing -->

## The People-First Case

> Accessibility is about people, not just compliance.

- Disabled constituents rely on government services daily.
- Benefits access, transit information, court filings, and emergency alerts all depend on accessibility.
- A centralized model delivers episodic attention.
- A hub-and-spoke model creates continuous, distributed accountability.

![The Accessible Icon: a wheelchair user leaning forward in motion, white on a blue square](accessible-icon.svg)

---

<!-- _class: content -->

## A Real-World Example

> 97% fewer critical findings in six months

- Improved accessibility across 15 websites
- Required Level Access training for content managers to sustain the work
- Raised the average accessibility score from 78% to 87%

![QR code linking to Level Access's case study on the New Mexico Department of Cultural Affairs](QR.png)
[Study on the New Mexico Department of Cultural Affairs](https://www.levelaccess.com/resources/how-the-new-mexico-dca-cut-critical-accessibility-findings-by-97/)

---

<!-- _class: qa -->

# Thank You! Questions?

- What barriers are slowing adoption in your organization?
- Where could a spoke model fit best?
- What needs to be true for the hub to be effective?

### Nat Tarnoff

Principal Accessibility Consultant, Level Access
W3C Accessibility Guidelines Working Group
[nat.tarnoff@levelaccess.com](mailto:nat.tarnoff@levelaccess.com) · [tarnoff.info](https://tarnoff.info)

![Nat's dog Graham, a fawn Great Dane with a black mask, smiling and shaking hands](graham.jpg)
