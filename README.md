# Accountability Continuity

**Wenwen (Celine) Zhang · Independent research in progress**

## Why I started

As AI takes on more tasks we once thought only people could do, **what does it mean to be human, and what do we value about being human?**

When I was studying economics at the University of San Francisco, I was cautiously optimistic about what AI might help people do. I hadn’t expected its capabilities to change so quickly. I can understand both the curiosity and the fear in debates about AI replacing people or even threatening human survival. I take AI safety and governance seriously, including the question of who gets to decide what we entrust to these systems. My own starting point is a hope. Working with AI could give people more room to reflect, learn, and connect with one another. I want to understand when that actually happens.

I care about empathy because of what it means to the person on the receiving end. AI might help me find the words to reach out to a friend. What matters to my friend may be that I listen to the answer, let it change my understanding, and check in again tomorrow. Even if a system can draft a thoughtful message, there is still value in my learning to be more attentive. My essay *The Gap That Can't Close* ([revised version](the-gap-that-cant-close-v2.md) · [original version](the-gap-that-cant-close.md)) and my [reflection on purpose and judgment](docs/purpose-judgment-and-accountability.md) explore this broader interest in human flourishing.

Learning raises a similar question. A student might use AI to discover a second way to solve a problem. Beyond finishing the assignment faster, can they explain why that approach works and recognize when to use it again?

At the University of Chicago, I encountered a version of that question in my own work. I checked AI-generated industry codes against official definitions. To decide whether a code fit, I had to compare what a firm actually made with what the category covered. Working through a close call helped me see what to look for in the next case. That experience gave my research a starting point. **Under what conditions does working with AI help people develop their own judgment?**

## Where I am looking now

I study how teams divide work when AI drafts a recommendation and a person must decide what happens next. Who decides what a good outcome is? Does the person responsible have the evidence, time, and authority to act?

Imagine a team building a dataset. Its goal is to produce reliable classifications, but its workflow requires a code for every entry. When a source is ambiguous, even a careful reviewer has to guess. Letting that reviewer mark a case as uncertain would give them a way to serve the original goal. This is an example of a design question, not a finding about a particular team.

## The first comparison

**Does putting evidence beside an AI recommendation make it easier to check, or just easier to believe?** In the proposed study, both groups review the same kinds of fictional cases. One sees the relevant passage immediately; the other can reveal the identical passage with one click. I would count both errors caught and correct recommendations sent back unnecessarily. Sending more cases back is not necessarily better judgment.

The cases, allocation code, and synthetic analysis checks are in place. No participants have taken part. The comparison concerns decisions under a given rule; it cannot tell us how a team should choose the rule, or whether someone is thinking independently.

I’ve also written about [when an extra review step might help, and what a review tool could look like](docs/positive-friction-and-product-directions.md). That’s a separate idea from the first comparison.

## From proposal to pilot

On November 15, 2026, Foresight Institute invited me to pitch *Easier to Check or Easier to Believe? Putting Evidence Beside AI Recommendations* at its Vision Weekend Idea Grant Competition. I’m exploring small grants and fellowships to run the pilot. I’d also like to hear from people who review AI-drafted work. When you flag a mistake, who can change the decision? If a colleague catches something you missed, how do you find out?

On November 28, 2026, I submitted an extended abstract on evidence access and human oversight to Columbia’s *AI and the Future of Work* conference. I wrote about the workplace conversations behind it in [Once AI Enters the Workflow, the Problem Is Psychology](docs/once-ai-enters-the-workflow.md).

## Start here

1. [Research questions](RESEARCH_PROGRAM.md) — how the organizational, measurement, and learning questions fit together.
2. [Research status and contributions](RESEARCH_STATUS.md) — what is complete, what is proposed, and where AI tools helped.
3. [Evidence-access pilot](studies/organizational-coordination/evidence-access-pilot/README.md) — the two interfaces, fictional cases, and reproducible checks.
4. [OversightBench release-review demo](demo/index.html) — a simulated workbench; practice records are not participant findings.

## Other ways to explore the work

- **Measurement.** The [model walkthrough, in English and Chinese](simulations/override_identification_v2/PLAIN_LANGUAGE_GUIDE.md) shows why the same rate of human overrides can arise from more accurate AI or less human checking. This is a mathematical example under stated assumptions.
- **Simulation checks.** The [November 9 audit](simulations/override_identification_v2/VERIFICATION_2026-11-09.md) records the model checks, corrected fictional assignment, and matched-sample numerical comparisons. It separates statistical simulation from preset-response software tests.
- **Organizations.** A [field-study reading](readings/checking-and-work-dependencies-2026-12-02.md) asks what happens between seeing output, checking it and obtaining what is needed to proceed. The [reading notes](readings/README.md) follow how work passes between people. A [pandas handoff trace](readings/notice-assignment-and-implementation-2026-11-19.md) separates notice, assignment, acknowledgment and integration. A [historical workflow reading](readings/workflow-norms-and-accepted-work-2026-11-22.md) compares those events with written guidance. The [pre-triage reading](readings/before-the-clock-starts-2026-11-17.md) uses observed patient journeys to examine which parts of a handoff a timestamp can show. The [English Wikipedia patrol case](readings/ip-access-and-patrol-work-2026-11-15.md) examines how role-based IP access changes the route for investigating edits and what closure time can show about the work. One [public review record](readings/review-to-implementation-2026-11-07.md) links a request to a reply and a change in a released artifact. It does not show whether the change helped users. A [non-adoption contrast](readings/non-adoption-and-criteria-2026-11-09.md) separates an explicit refusal from an unreceived request, with readiness and comprehension limits. The [public-document pilot](studies/organizational-feedback/README.md) traces other reported issues and responses. A [scoped-outcome reading](readings/recovery-and-outcome-scope-2026-11-11.md) keeps execution, restoration and later prevention separate. A [routine editor case](readings/position-and-shortcut-2026-11-13.md) shows why verification belongs to a specific task, route and version.
- **Learning.** A [test-resource and delay reading](readings/learning-during-tests-and-later-retention-2026-11-30.md) separates what different assessments could establish. Readings on [recording reasons](readings/elicited-reasons-and-independent-performance-2026-11-26.md) and [generating versus evaluating solutions](readings/generating-and-evaluating-solutions-2026-11-28.md) identify different evidence requirements for independent judgment. A [located source audit](readings/decision-revision-and-later-learning-2026-11-24.md) distinguishes decision revision, subsequent independent answers and retention. A [separate three-group proposal](studies/ai-advice-timing/DRAFT_PROTOCOL.md) asks whether seeing AI advice before or after forming an initial judgment affects later performance without AI. The [youth design](studies/youth-advice-workflow/README.md) is a further proposal. Neither study has participant results.
- **How the ideas developed.** The [research log](research-log.md) records changes in thinking. The [early index proposal](identification-strategy.md) is preserved as a historical design. It is not a validated measure of responsibility.

My background is in development economics and public policy. The questions and research motivation are mine; AI tools contributed substantially to design, code, and writing. I welcome feedback on whether the proposed comparisons can answer the questions they pose.
