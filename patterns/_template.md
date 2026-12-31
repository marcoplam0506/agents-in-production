# <short name for the pattern>

**One sentence: the general shape of this failure.**

## What failed

What was observable. Be specific about what the agent did and what the system did with it.
State whether the failure was caught by a person, by a check, or by a downstream consequence.

## Why it failed

The structural cause. Aim for a sentence that would still be true in a different codebase.
If the honest answer is "the model is unreliable at this", say so, and then say what that implies
about where the work belongs.

## What stops it

The check. Link to `../checks/<file>` if there is code. If there is no code answer yet, say what
would need to be true for there to be one.

## Did it hold

What this has caught since it shipped. If it has not shipped, or has not been exercised, say that
plainly. Untested is a valid status. Unknown is not.
