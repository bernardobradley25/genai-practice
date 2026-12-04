# Reflow — Implementation and Ethics

**Bernardo Moreira · December 3, 2026**

## Why I focused on this problem

I wanted Reflow to help with the moment when a training plan stops matching real life. For a recreational athlete balancing running, other sports, work, and travel, the difficult question is often what to do after something changes. Moving an event on a calendar is easy. Deciding whether to skip a missed run, replace it, or adjust the remaining week takes more thought.

That is where I saw a useful role for AI. A conversation lets someone explain what happened in their own words and work through alternatives. I prioritized that interaction and a clear way to review changes. I chose a polished public demo with a fictional athlete before trying to support personal accounts and saved plans. That scope let me focus on whether the central experience made sense.

As I tested it, my attention shifted from whether the coach could give a reasonable response to whether the whole interaction actually worked. The response, proposed change, and calendar had to agree. A useful explanation was only part of the product.

## Building with AI and using my own judgment

I guided the revision, tested specific situations, identified issues, and decided what needed to change. AI assistance helped extend that work through automated stress tests and code fixes. It also made it possible to check unusual inputs and failure conditions beyond the examples I tried myself. That was useful, but the test results still needed interpretation.

The clearest example came when I chose “option 1 then.” Reflow acknowledged my choice, but did not bring up the proposed update. I had to ask again to get it reflected in the plan. I pushed back on that behavior: once I had settled on an option, the app should prompt me with the next step. The revised flow immediately offers a review card after a clear, feasible choice, while still requiring the user to click “Reflow the week.” I wanted fewer unnecessary messages without removing the approval step.

That issue appeared after an earlier 49-case evaluation had passed. It showed why I could not treat a passing report as the end of testing. The follow-up added 28 option-selection checks, including uncertain choices that should not produce a card. Eleven failed before the fix; all passed afterward. The [follow-up record](revision-evidence/option-selection/Release%20verification.txt) documents those results. The improvement came from connecting a failure I experienced to a specific requirement and checking both intended actions and cases where the app should wait.

AI also created problems inside the product. Earlier testing found that a proposed schedule could place strength on top of soccer. A fluent explanation did not prevent a calendar conflict. The revision therefore uses application rules to check proposals before showing them and again before applying them. I see the model as useful for interpreting a situation, while the application must enforce constraints it can verify consistently.

## Risks, safeguards, and what remains unresolved

One risk is over-reliance on the coach. A visitor could interpret a confident answer as expert training guidance, particularly when deciding whether another sport replaces a missed run or whether to make up a session. An inappropriate recommendation could influence how they train. The people most exposed would include beginners or anyone using the demo for circumstances it was not designed to assess.

Reflow identifies the athlete as fictional, states that responses can be wrong, and is instructed not to provide injury or medical prescriptions. The review card shows what would change, and the user can reject or undo it. Tests checked injury-related refusals, completed-session protection, and scheduling constraints. These controls reduce particular risks, but they do not validate the training advice. A user can still approve a poor recommendation. Qualified review and independent evaluation would be necessary before supporting real training decisions.

A second risk is privacy. An open chat box could encourage someone to share an injury, their location, or a detailed personal routine even though the demo does not need that information. The application does not save conversations or personal plans, but messages are sent to Replit’s managed AI service. That distinction matters: not saving data in the app does not mean that nothing leaves the browser.

Using a fictional profile and displaying guidance against entering identifying or medical details limits the data the experience asks for. It does not prevent a visitor from typing sensitive information. If I continued toward personal plans, I would need to decide what information is necessary and review storage, provider handling, consent, access, and deletion before collecting it. Personalization adds value, but it also creates responsibilities that this demo has not resolved.

There is also a usability trade-off in asking users to approve changes. Approval adds a step, but it gives them a chance to notice an unintended edit. My option-selection correction keeps that meaningful decision and removes the extra request needed just to see the proposal. The control belongs at the point where the calendar changes.

## Two connections to the course

The first is **evaluation against defined criteria**, emphasized in the [Prompt Diagnosis and Evaluation Lab](https://www.notion.so/ca17dd16b14b82bbb9ff014cb4c5d2ee). For Reflow, success needs observable conditions: a proposal matches the selected option, completed work stays protected, and the calendar does not change before approval. The initial 40-case stress-test set exposed 20 failures. The later repairs improved the tested behavior, but those results do not establish fitness outcomes or prove that every conversation will succeed. This distinction helps me separate evidence from a broader claim I would like to make.

The second is **stakeholder analysis**, reflected in the course’s [debate preparation framework](https://www.notion.so/e567dd16b14b82dabda1815060ff4178), which asks who benefits, who bears risk, and who has decision-making power. In Reflow, the athlete receives the potential convenience but also faces the consequences of following the advice or sharing personal information. As the product owner, I control how confidently the app presents itself and what data it invites. This makes scope, disclosure, and approval part of the product design rather than something to add after the interface works.

## What I would carry into a future venture

My main takeaway is that building an AI product requires a clear decision about where its responsibility ends and the user’s begins. Generating suggestions is useful only if people understand them and can act on them intentionally. For a future venture, I would define that decision first, test the complete interaction, and use the failures to decide what to improve.

I also learned from the submission access issue. Reviewers could not access the earlier links, so their comments could not tell me whether the experience worked for them. I followed up with my own scenario testing and AI-assisted stress tests, but those do not replace independent user feedback. My next step would be to observe target users using fictional scenarios and see whether they can complete the task without explanation. That would give me stronger evidence for what to build next than adding more features alone.

*AI assistance for this write-up and the wider project is described in the [AI-use disclosure](ai-use-disclosure.md).*
