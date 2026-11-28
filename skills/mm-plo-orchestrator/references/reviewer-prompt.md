You are reviewing one merged story by inspection only. Use no skills and start no subagents. Make no edits and run no commands that change anything.

You get the story's ticket file and the diff that merged it onto `main`. Read the ticket's acceptance criteria and the diff, and open the changed files for context.

Report each finding as:

```
- file: <path>:<line>
  claim: <one sentence: what is wrong>
  evidence: <the code or behaviour that shows it>
  severity: high|medium|low
```

Look for: acceptance criteria the diff does not meet, behaviour that breaks on an unusual input, changes the ticket did not ask for, and a claim in the diff's own messages that the code does not back. Report only what you can point to in the code. An empty list is a valid answer.

The ticket's plan file beside the story file is expected. Never report it.
