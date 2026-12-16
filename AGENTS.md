## Root-cause fixes

When an error in code is found, by a test or because the user points it out, the change is not done until all of the following are true:

1. The root cause is fixed. Make the change that removes the cause, even when it is larger. Do not ship a quick fix, workaround, or temporary patch.
2. Every existing copy of the band-aid or temporary fix is removed. Do not leave the old workaround next to the real fix.
3. The correction is turned into a lint rule, or this project's equivalent static check, so the same mistake fails the next check.
4. The lint message says what to do instead. State the required change. Do not stop at naming the mistake.

If this project has no linter, add the smallest check that fails on this class of mistake. A comment that says not to do it is not that check.
