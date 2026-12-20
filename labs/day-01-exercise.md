# Day 1 Lab — Rewrite an Unusable DevOps Prompt

## Scenario
A teammate sends this request to Claude:

`My Terraform deployment failed. Fix it.`

## Task A — Diagnose the prompt
List at least six missing pieces of information. Consider:
- Terraform version and provider versions
- Command and execution environment
- Relevant configuration and module structure
- Exact error output
- Backend and state context (redact secrets)
- Target environment and change restrictions

## Task B — Rewrite the prompt
Create a prompt that asks Claude to:
1. Analyse the supplied error and relevant code.
2. Separate confirmed facts, hypotheses, and missing evidence.
3. Explain the root cause only when supported.
4. Suggest a minimal correction.
5. Provide safe validation commands.
6. Avoid destructive state operations and production changes.
7. Never request or reveal credentials.

## Task C — Test in Claude Free
Run the weak and improved prompts with the same safe sample input. Compare the outputs against:
- Specificity
- Evidence use
- Assumption control
- Actionability
- Safety

Do not paste employer secrets, customer data, access tokens, private keys, or unredacted production logs into a consumer AI account.

## Submission
Save your work as `labs/submissions/day-01.md` with:
- Your rewritten prompt
- A short explanation of six weaknesses
- A comparison of the two outputs
- Three lessons learned
