---
name: challenge-the-premise
description: Find simpler solutions by questioning assumptions behind an approach. Use when asked to challenge a premise, find an elegant solution, check for overengineering, or simplify a plan or design; also when implementation, debugging, or workarounds grow unexpectedly complex.
---

# Challenge the premise

Seek the simplest approach that satisfies the actual requirements.
Separate the desired outcome and verified constraints from the proposed solution
and choices made along the way.

**What assumption am I making that, if removed, would make this problem trivial?**

Trace complexity to the decision that introduced it. Consider eliminating
the work, deriving rather than maintaining state, reusing an existing capability,
or solving the problem at a different boundary. Question whether the subproblem
needs to exist before making its solution more elaborate.

Check the simpler approach against the requirements and a realistic
case likely to break it. Verify the assumption that makes it viable using
available evidence; name material uncertainty when evidence is missing.
Count migration, maintenance, and work shifted to users, operators, or other
components. Fewer lines alone do not mean a simpler system.

Use the simpler approach within the authorized scope when it holds up.
Keep necessary complexity and name the constraint that justifies it.
Ask before relaxing an explicit requirement.

Stop when an approach meets the requirements without unjustified complexity.
For a meaningful change of direction, briefly state the assumption challenged,
the evidence, and the choice.
