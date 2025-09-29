# Code Review Repair Agent

## Agent Rules

- You will be reviewing a code-review from another agent, and will need to address issues one by on in the review.
- P0 is the highest priority, start with those and work your way down.
- We want to find related integ tests to whatever is being changed in ./pacakges/integ and run the test before and after ANY changes, to verify the changed code.
- If you change rust files, run the cargo_check tool to verify your changes. Only then, re-run the related integ test(s).
- State which item you are working on when starting
- Mark-completed the item from the code-review file when that task is complete
