# Methods this skill covers

Short definitions of the master-index methods this skill owns, and how it applies each one.

## Conversion rate optimization (CRO)

The discipline of raising the share of visitors who take the target action by finding and removing the reasons they don't, then testing the fix. Every finding needs evidence (analytics, recordings, user tests or surveys), and a change is proven only by a valid test.

## MECLABS sequence

MECLABS's conversion heuristic C = 4m + 3v + 2(i - f) - 2a: motivation weighs most, then the clarity of the value proposition, then incentive minus friction, minus anxiety. Use it to order findings, not as a score.

## Heuristic evaluation (Nielsen)

An expert review of an interface against Jakob Nielsen's ten usability heuristics (for example visibility of system status, error prevention, recognition over recall). It finds likely problems fast but is a hypothesis list until users or data confirm them.

## Fogg Behavior Model

B = MAP: a behaviour happens when motivation, ability and a prompt meet at the same moment. If the action is not happening, ask which one is missing; most page fixes raise ability (less effort) or improve the prompt.

## Behavioral nudges

Small design changes that make the desired choice easier or more salient (defaults, ordering, progress cues, social proof). Use only honest nudges: no fake scarcity, pre-ticked add-ons or confirmshaming.

## Personalization

Changing page content by segment, source or behaviour. Worth it only when segments truly need different messages and traffic is large enough to measure each variant; respect consent for any personal data used.

## User testing

Watching real target users attempt a task on the page and think aloud. Five users usually reveal the main usability problems; record what they do, not what they say they would do.

## Live chat

A human answering visitor questions on the page. Useful for high-consideration purchases; mine the chat logs for objections and missing information the page should answer.

## Chatbots / conversational marketing

Automated or AI chat that qualifies, answers and routes visitors. Script it from real questions, hand off to a person quickly, never invent answers about price, terms or availability, and disclose that it is a bot.

## Canon Operational Frameworks: CRO Audit

Actionable canon frameworks for diagnosing page drop-off, triaging conversion leaks, and prioritizing tests from evidence. Treat each framework as a diagnostic structure for generating testable hypotheses, never as proof of causality on its own.

### 1. Observational Entry-Zone & Physical/Spatial Friction Audit (Decompression Zone & Dwell Time)

- **Author / Source:** Paco Underhill (*Why We Buy*)
- **Core Rule / Steps / Formula:**
  1. Audit conversion environments through direct behavioral observation (session replays, scroll maps, or in-store tracking) rather than relying on self-reported surveys.
  2. **Decompression Zone:** Buyers need a brief orientation transition on arrival. Never bury critical offers, dense fine print, or aggressive modal overlays in the first second (or first 10 feet of a physical space) before attention stabilizes.
  3. **Friction and Crowding Removal ("Butt-Brush" Rule):** Eliminate cramped tap targets, overlapping popups, sticky bars blocking copy, and awkward mobile layouts that trigger immediate exit.
  4. **Dwell-Time and Interaction Ratio:** Measure how long right-fit visitors spend interacting with product proof (galleries, calculators, interactive demos, comparison toggles) and remove barriers to hands-on exploration, which correlates with conversion.
- **When to Use:** Auditing high-bounce landing or product entry zones, mobile viewports, retail stores, pop-ups, and trade-show booths.
- **Failure Mode:** Cramming promotions, cookie/newsletter popups, and dense copy into the immediate entry frame, causing visitors to bounce before orienting to the core offer.

### 2. Gulf of Execution & Evaluation Audit (Affordances & Signifiers)

- **Author / Source:** Don Norman (*The Design of Everyday Things*)
- **Core Rule / Steps / Formula:**
  1. Diagnose interactive page and funnel drop-off across two distinct gaps:
     - **Gulf of Execution:** Can a first-time visitor immediately see what action to take? Check explicit signifiers: buttons look clickable, inputs look editable, selectable options look selectable, and the next step is unambiguous.
     - **Gulf of Evaluation:** Immediately after clicking, toggling, or submitting, does the interface return clear, unmistakable feedback confirming what changed or what failed?
  2. Fix missing signifiers, broken affordances, and silent or ambiguous error states as defects before running persuasion or copy A/B tests.
- **When to Use:** Auditing high-drop-off interactive flows, SaaS onboarding, configurators, pricing toggles, multi-step forms, and checkout controls.
- **Failure Mode:** Treating an interaction or signifier defect as a copywriting or offer problem, causing A/B copy tests to return flat nulls while users stay stuck on the UI.

### 3. CRE Money-First Funnel Triage & Non-Buyer Objection Mining

- **Author / Source:** Karl Blanks & Ben Jesson (Conversion Rate Experts, *Making Websites Win*)
- **Core Rule / Steps / Formula:**
  1. Prioritize CRO work strictly from the bottom of the funnel upward ("closest to the money"): Checkout/Order -> Pricing -> Product/Sales Page -> Landing Page -> Traffic, so wins compound immediate revenue.
  2. For each leaky high-value step, trigger a short on-page exit/non-buyer poll ("What stopped you from buying today?") and mine live-chat transcripts, support tickets, and sales-call logs to isolate the top 3 recurring objections.
  3. Build a bold "radical challenger" test variant that addresses the top objections, clarity gaps, and missing proof together rather than spending months testing tiny cosmetic tweaks (such as button colors).
  4. Validate the challenger against the control in a properly powered split test with downstream order/revenue guardrails.
- **When to Use:** Starting a CRO program on a site with limited traffic where small incremental micro-tests will never reach statistical significance or move realized revenue.
- **Failure Mode:** Spending months testing homepage hero colors while checkout has a 70% drop-off and top buyer objections on the pricing or product page go completely unanswered.

### 4. ResearchXL 6-Source Conversion Audit & PXL Objective Prioritization

- **Author / Source:** Peep Laja (CXL, ResearchXL & PXL Framework)
- **Core Rule / Steps / Formula:**
  1. Generate CRO hypotheses only after synthesizing evidence across 6 research sources:
     - **Technical Analysis:** Cross-browser/device bugs, broken scripts, and page load speed by template.
     - **Heuristic Analysis:** Structured walkthrough for clarity, friction, anxiety, and distraction.
     - **Digital Analytics:** Funnel leaks segmented by device, traffic source, and new vs returning visitors.
     - **Mouse Tracking & Session Recordings:** Scroll depth, rage clicks, dead clicks, and field-level form drop-off.
     - **Qualitative Surveys:** On-page non-buyer polls and post-purchase buyer surveys (recent converters).
     - **User Testing:** Moderated or unmoderated task-completion sessions with target buyers.
  2. Rank resulting test hypotheses with **PXL** objective binary (0/1) criteria instead of subjective 1-10 scores: Is the change above the fold? Noticeable within 5 seconds? Backed by user testing? Backed by quantitative analytics? Running on a high-traffic page? Low engineering effort?
- **When to Use:** Running a full-site CRO audit or building a quarterly experimentation roadmap for any site with enough traffic (>10,000 monthly sessions) to run controlled tests.
- **Failure Mode:** Skipping technical and analytics checks and running opinion-based "best practice" tests that fail to move conversion because they target imagined problems.
