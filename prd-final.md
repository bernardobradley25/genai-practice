# Reflow — Final Product Requirements Document

**Bernardo Moreira · December 3, 2026**

**Scope:** Public demo of one fictional athlete’s week, based on the November 23 checkpoint revision.

[Live prototype](https://reflow-training-coach.replit.app/) · [Source and checkpoint documentation](https://github.com/bernardobradley25/genai-practice)

## 1. Problem and primary user

Reflow is for adult recreational athletes balancing running, other sports, strength, work, and everyday life. Their week does not always follow the plan: they might miss a run, play soccer instead, or lose access to their usual routine while traveling.

The workaround is to move workouts manually and guess what to skip or make up. A calendar shows free time, but does not explain how a change affects the week. I wanted Reflow to make that decision easier: discuss what happened, understand the options, and review an adjustment before committing.

The intended benefit is a clearer next step with less manual planning. Better adherence or fitness outcomes remain unproven. Visitors explore Jordan M.’s fictional week and comfortable-10K goal rather than enter a personal training profile.

## 2. Central user journey

1. **See the week.** The visitor opens the demo and sees running, soccer, strength, and recovery time, alongside the AI coach. Sample prompts make it easy to start.
2. **Explain what changed.** For example: “I missed Tuesday’s easy run because of work.” The coach uses the current week and asks for details when timing, effort, or the activity is unclear.
3. **Discuss the options.** The visitor can compare alternatives without changing the calendar. The coach explains trade-offs rather than treating every missed workout as something that must be made up.
4. **Choose and review.** A clear choice such as “option 1 then” should bring up the proposed update immediately when enough information is available. The card compares the original and proposed sessions and shows the calculated run/sport-day total.
5. **Apply or keep the week.** Only clicking **Reflow the week** applies the proposal. **Keep current week** dismisses it. **Undo last change** restores the previous calendar.

In the missed-run example, accepting no make-up work still means changing Tuesday from planned to missed. The other sessions stay in place. This makes the decision visible in the plan without adding another workout.

## 3. Features and current status

| Capability | Status in the submitted prototype |
| --- | --- |
| Weekly calendar and sample athlete | Functional interface with fictional, predefined data; one displayed week. |
| Conversational coach | Live AI generates responses, asks questions, and proposes adjustments. |
| Supported activities | Run, Soccer, Surf, Swim, and Strength; edits use existing session slots. |
| Plan review and control | Functional original/proposed comparison, explicit apply, dismiss, and undo. |
| Schedule checks | Functional shared rules block overlaps, invalid times/durations, changes to completed sessions, and more than five run/sport days. Strength is counted separately but checked for overlap. |
| Recovery from errors | Stop reply, retained drafts after failures, new chat, and reset are implemented. |
| Personalization and persistence | Partial: adapts to the conversation and sample week, but has no accounts or saved personal plans. Refreshing resets the demo. |
| Calendar integrations and longer planning | Not implemented: calendar sync/export, next-week planning, and timezone conversion. |
| Coaching effectiveness | Unvalidated: no demonstrated fitness benefit, medical validation, or independent athlete study. |

The athlete and starting plan are simulated; the coaching is live AI. Some local tests use scripted responses. No person manually writes the live responses; the visitor approves and verifies changes.

## 4. AI role and why it fits

The AI interprets everyday language, asks follow-up questions, and proposes adjustments. Inputs are the recent conversation, current sessions, calculated calendar facts, and product instructions. Outputs are explanations and, when appropriate, a structured proposal for existing sessions.

AI handles varied descriptions and incomplete information. Templates can cover fixed scenarios, and search can supply general guidance; neither alone connects a conversation to this particular week. That connection is the value I am exploring, without claiming that AI replaces a qualified coach.

Rules check times, overlaps, supported activities, completed sessions, and calendar limits. They cannot establish whether advice is physiologically appropriate. The model is instructed not to treat other sports as exact running equivalents. Without reviewed training references, its explanations can still be wrong.

## 5. Implementation overview

The React/TypeScript interface displays the calendar and chat and holds the demo’s current state in the browser. An Express API checks the request and sends the conversation and current week to Replit’s managed OpenAI service. Responses stream back to the interface.

After a clear request or choice, the model can return a structured proposal. A shared validator checks it before offering the card and again before applying it. Older proposals become unavailable after calendar changes. Conversations and plans are not persisted by the prototype, but messages go to the external AI service; visitors are asked to use fictional information.

**Flow:** Visitor’s explanation → API and live AI → validated proposal → user review → calendar update.

## 6. Evidence and decisions

**Access comes before evaluation.** I submitted the earlier prototype, but three reviewers reported that they could not find or access the README, GitHub link, or app. The links were split across submission attempts, and the latest attempt did not include them. I added visible project links and clearer entry points. These comments support an access problem; they do not establish whether the coaching experience was useful. See the [feedback response](README.md#feedback-and-response).

**A plausible suggestion still needs validation.** Earlier testing showed that strength could be scheduled on top of soccer. That led to shared checks across all activities and an explicit review step. The 40-case stress-test baseline had 20 failures; after repairs, the expanded set passed 49 distinct cases: 25 live conversations, 16 API fault/load cases, and eight browser flows. See the [checkpoint test table](README.md#revision-test-results), [QA results](revision-evidence/qa-stress/QA%20release%20report.txt), and [before](revision-evidence/before-overlap.jpg)/[after](revision-evidence/after-conflict-blocked.jpg) comparison.

**A choice needs a visible next step.** In my later hands-on testing, “option 1 then” only produced an acknowledgment. I had to ask again to get the update into the plan. The fix connects a settled choice to the review card while keeping the apply button as the final approval. Of 28 added option-selection checks, 11 failed before the fix and all passed afterward. Seven targeted live scenarios and the browser apply flow also passed, bringing the automated regression suite to 100 checks. See the [fix](https://github.com/bernardobradley25/genai-practice/pull/7), [before transcript](revision-evidence/option-selection/baseline-live.json), and [follow-up results](revision-evidence/option-selection/Release%20verification.txt).

These November 23 results combine my scenario testing and AI-assisted QA under my direction, not independent participant research. The later option-selection failure shows that passing tests does not prove every conversation will work.

## 7. Limitations and next priorities

This demo supports one fictional week, with at most one run/sport session per day. Overnight sessions, additional session slots, and unsupported sports are outside its scope. Availability and intensity can be discussed, but are not fully enforced as structured constraints. The coach is instructed to avoid injury or medical prescriptions; that instruction and the calendar checks do not guarantee safe advice. Service limits are per process, so they are insufficient for controlling spending across a larger deployment.

My next priority is observed testing with target users using fictional data: can they explain a disruption, understand the trade-off, and apply the intended change without extra prompting? Qualified review of the guidance would precede real training use. Accounts, persistence, integrations, and stronger service controls would follow evidence of usefulness. This submission demonstrates the interaction and its controls, not readiness for unrestricted personal coaching.
