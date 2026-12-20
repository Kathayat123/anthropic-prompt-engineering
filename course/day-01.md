# Day 1 — What Prompt Engineering Actually Is

## Learning outcomes
By the end of this lesson, you should be able to:
1. Explain what an LLM does at a high level.
2. Distinguish a vague request from an operational prompt.
3. Identify task, context, constraints, and output format.
4. Improve a DevOps prompt without assuming the model knows your environment.

## 1. Core concept
A large language model (LLM) generates a response based on patterns learned during training and the context supplied in the conversation. It does not automatically know your organisation's architecture, deployment standards, repository conventions, or current production state.

Prompt engineering is the disciplined design and testing of instructions and context so that a model produces outputs that meet defined success criteria.

A prompt is not a guarantee of correctness. Treat outputs as proposals that require validation, especially for infrastructure and production operations.

## 2. A practical prompt structure
Use this starter framework:

- **Role:** What expertise should the model apply?
- **Task:** What exactly must it do?
- **Context:** What system, environment, and inputs are relevant?
- **Constraints:** What must it not assume or do?
- **Output:** What format should the answer follow?
- **Validation:** How should uncertainty and correctness be handled?

## 3. Weak vs improved example

### Weak
`Fix my Azure pipeline.`

Why it is weak:
- No YAML or error log is provided.
- No task or stage is identified.
- No runtime or agent context is provided.
- "Fix" could mean many things.
- No output or safety requirements exist.

### Improved
`Act as an Azure DevOps engineer. Review the Azure Pipelines YAML and error log I provide. Identify confirmed syntax or configuration errors separately from possible risks. For each finding, cite the relevant YAML line or log message, explain the likely cause, and propose the smallest safe correction. Do not invent service connection names, variable values, or execution results. Do not recommend running a production deployment. If required evidence is missing, ask for it. Return: (1) summary, (2) findings, (3) corrected YAML excerpt, (4) validation steps.`

Notice that the improved prompt defines the task, evidence, constraints, and output.

## 4. Success criteria
A useful prompt should be judged against observable criteria:
- Relevance: Does it address the actual task?
- Completeness: Does it cover required areas?
- Grounding: Does it distinguish evidence from assumptions?
- Format: Is the output usable?
- Safety: Does it avoid unsafe or unauthorised actions?

## 5. Key distinction
Prompt engineering is not merely adding a role such as "You are an expert". Role prompting can help establish perspective, but context, task definition, constraints, and evaluation are usually more important.

## Homework
Complete `../labs/day-01-exercise.md`.

## Reference reading
- Anthropic Prompting Best Practices: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- Anthropic Prompt Engineering Overview: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview
- Interactive tutorial: https://github.com/anthropics/prompt-eng-interactive-tutorial
