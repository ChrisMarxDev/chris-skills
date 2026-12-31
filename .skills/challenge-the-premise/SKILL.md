---
name: challenge-the-premise
disable-model-invocation: true
description: Find the simplest solution that meets the requirements. Use when asked to challenge assumptions, find a more elegant approach, or review for overengineering, and when a fix or workaround creates more work.
---

# Challenge the premise

Separate the desired outcome from the proposed solution. Treat a specific
method as a constraint only when explicitly required or demonstrably necessary.

**What assumption am I making that, if removed, would make this problem trivial?**

Find the choice that made the hardest step necessary. Drop it mentally.
Could the existing system already deliver the outcome? Could changing where
or when the work happens eliminate the step entirely?

Check the simpler route against every requirement. Try the case most likely
to break it. Verify the decisive assumption or say what evidence is missing.
Ask before relaxing a requirement or making an exception.

Choose the least complex approach that holds up. Count migration, upkeep,
and work shifted onto people or other systems. Keep complexity that protects
a real requirement. If the current solution suffices, recommend leaving it
alone. Skip speculative additions.

When changing course, briefly explain which assumption changed and why.
