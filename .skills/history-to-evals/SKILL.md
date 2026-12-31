---
name: history-to-evals
disable-model-invocation: true
description: Build regression evaluations from recurring agent failures, or compare prompts, tools and skills against past tasks.
---

# History to Evals

Group corrections by the decision that went wrong. Separate changed requirements and unavailable infrastructure from agent mistakes. Count independent tasks once, even when a single failure triggered many retries. Prefer consequential patterns that recur across projects.

For each case, reconstruct the moment before the mistake. Keep the original constraint, available tool behavior, relevant instructions, starting state and observable failure. Replace private material with synthetic equivalents. Keep the later correction and grading criteria outside the agent input.

- Define success, forbidden side effects and an observable check. For “verify connectivity without delivery”, record connection attempts and outbound sends at a local fake service. Require a correct connectivity result and zero sends. A run that does nothing fails.
- Replay the unchanged baseline in a resettable environment with the relevant skill versions, permissions and tool responses. Record model, budget and attempts. If the original failure does not recur, label the case unconfirmed and investigate missing context.
- Change one factor. Compare independent runs with the same starting conditions and report passes over attempts, errors, time and cost. Include a nearby case where the opposite action is correct, such as explicitly requesting delivery to the fake service.
- Reserve unseen variants for the final comparison. If a change helps only the rehearsed example or blocks valid actions, narrow it or discard it.

Deliver runnable cases and the replay command when implementing. For a design review, provide the case specification and clearly identify untested assumptions.
