---
title: Must-Remember drill
code: MR
minutes: 30
description: 35 short recall questions from guide v1.2. Shuffled on every attempt.
shuffle: always
---
# SET MR (must-remember drill, CCAR-F guide v1.2)

Original practice questions. They follow the domains and task statements of the CCAR-F exam guide v1.2 (December 2026).

### D1 Agentic Architecture & Orchestration

**MR1.** Which `stop_reason` value means "run the tools and continue"? #core
- A. `"max_tokens"`
- B. `"stop"`
- C. `"tool_use"`
- D. `"end_turn"`

**MR2.** Which signal must NOT control the end of an agent loop?
- A. The word "done" in the assistant text
- B. `stop_reason` with the value `"end_turn"`
- C. The structured stop field of the API reply
- D. `stop_reason` with the value `"tool_use"`

**MR3.** Who controls the communication between subagents?
- A. The MCP server
- B. The first subagent
- C. The user
- D. The coordinator

**MR4.** What does a subagent inherit from the coordinator's conversation? #core
- A. All earlier tool results
- B. Nothing; the necessary context must be in its prompt
- C. The last five messages
- D. The full conversation history

**MR5.** Which entry must be in `allowedTools`, so that a coordinator can start subagents? #core
- A. `"Bash"`
- B. `"Task"`
- C. `"Fork"`
- D. `"Agent.start"`

**MR6.** How do you start subagents in parallel?
- A. A higher `max_tokens` value
- B. One `Task` call in each turn
- C. One `Task` call with a list of names
- D. Several `Task` calls in one response

**MR7.** A business rule must hold in 100% of cases. What do you use? #core
- A. More few-shot examples
- B. A lower temperature
- C. Enforcement in code, such as a hook or a gate
- D. A stronger system prompt

**MR8.** Which hook changes a tool result before the model reads it?
- A. `PostToolUse`
- B. `SessionStart`
- C. `Stop`
- D. `Notification`

**MR9.** Predictable steps need prompt chaining. What do open investigations need?
- A. Dynamic decomposition
- B. The batch API
- C. A fixed pipeline
- D. A longer prompt

**MR10.** Which feature makes independent branches from one shared analysis?
- A. `/memory`
- B. `--resume`
- C. `fork_session`
- D. `/compact`

**MR11.** Old tool results are stale. What is more reliable than a resumed session?
- A. A new session with a structured summary
- B. A longer resumed session
- C. A forked session with the same results
- D. A session with more tools

### D2 Tool Design & MCP Integration

**MR12.** What is the main signal that Claude uses to select a tool? #core
- A. The number of parameters
- B. The length of the tool name
- C. The order in the tool list
- D. The tool description

**MR13.** Which flag tells the agent that an MCP tool failed? #core
- A. `retry-after`
- B. `failed: 1`
- C. `isError`
- D. `stop_reason`

**MR14.** Which error type is normally retryable?
- A. Permission
- B. Transient, such as a timeout
- C. Validation
- D. Business rule

**MR15.** A search runs correctly and finds nothing. Is this an error?
- A. No, it is a valid empty result
- B. Yes, a validation error
- C. Yes, a transient error
- D. Yes, a permission error

**MR16.** Which `tool_choice` value forces some tool, but not a specific one?
- A. `{"type": "tool", "name": "x"}`
- B. `"auto"`
- C. `"none"`
- D. `"any"`

**MR17.** An agent has 18 tools and selects them badly. What does the guide recommend?
- A. 30 tools with better descriptions
- B. 18 tools with shorter names
- C. Only the tools that its role needs, approximately 4–5
- D. One tool that does all tasks

**MR18.** Where do you configure an MCP server for the full team? #core
- A. `CLAUDE.md`
- B. `.mcp.json` in the project
- C. `SKILL.md`
- D. `~/.claude.json`

**MR19.** Which tool finds text in files, and which tool finds files by name?
- A. Read finds text; Edit finds names
- B. Grep finds text; Glob finds names
- C. Bash finds text; Write finds names
- D. Glob finds text; Grep finds names

**MR20.** Edit cannot find a unique match. What is the fallback?
- A. Read, then Write
- B. Grep, then Grep
- C. Glob, then Edit
- D. Bash, then Glob

### D3 Claude Code Configuration & Workflows

**MR21.** Which file gives instructions to only one user? #core
- A. `~/.claude/CLAUDE.md`
- B. `CLAUDE.md` in a subdirectory
- C. `CLAUDE.md` in the repository root
- D. `.claude/CLAUDE.md` in the repository

**MR22.** Which command shows the memory files that are loaded?
- A. `/review`
- B. `/compact`
- C. `/fork`
- D. `/memory`

**MR23.** An action must run after each edit. Where do you configure it?
- A. In a tool description
- B. In `REVIEW.md`
- C. In `CLAUDE.md`
- D. In a hook

**MR24.** Which frontmatter option runs a skill in an isolated context?
- A. `allowed-tools`
- B. `paths`
- C. `context: fork`
- D. `argument-hint`

**MR25.** Which frontmatter field makes a rules file load only for matching files? #core
- A. `context`
- B. `paths`
- C. `argument-hint`
- D. `allowed-tools`

**MR26.** Which task needs plan mode?
- A. A new label for one button
- B. A corrected spelling error
- C. A library migration in 45 files
- D. A null check in one function

**MR27.** Which flag runs Claude Code without interactive input? #core
- A. `--resume`
- B. `-p`
- C. `-i`
- D. `--json-schema`

**MR28.** Which flag limits the cost of a CI run?
- A. `--output-format`
- B. `--append-system-prompt`
- C. `--max-budget-usd`
- D. `--max-turns`

### D4 Prompt Engineering & Structured Output

**MR29.** Which instruction gives better review precision?
- A. "Do a careful review."
- B. "Report only high-confidence problems."
- C. "Be conservative."
- D. "Report SQL injection. Skip naming."

**MR30.** Which errors does a strict JSON schema NOT prevent? #core
- A. Missing brackets
- B. Incorrect data types
- C. Semantic errors
- D. Unknown field names

**MR31.** A value is possibly not in the document. How do you define the field?
- A. Nullable or optional
- B. As an enum with one value
- C. As a constant
- D. Required

**MR32.** Which statement about the Message Batches API is correct? #core
- A. The same cost, with multi-turn tool calls
- B. A higher cost, with priority processing
- C. 50% lower cost, results in 5 minutes
- D. 50% lower cost, up to 24 hours, no latency guarantee

**MR33.** Who should review code that Claude generated?
- A. The same session with extended thinking
- B. An independent Claude instance
- C. The same session after `/compact`
- D. The same session with a critical prompt

### D5 Context Management & Reliability

**MR34.** Where do you keep exact amounts and dates in a long conversation? #core
- A. In the tool descriptions
- B. In a "case facts" block outside the summary
- C. Only in the first message
- D. In the middle of the summary

**MR35.** When must an agent escalate immediately? #core
- A. When the customer asks for a person
- B. When the customer uses negative words
- C. When the model reports 80% confidence
- D. When the message is long

# ANSWER KEY & REASONING

**MR1 – C.** `"tool_use"` continues the loop. `"end_turn"` stops it. *(Task 1.1)*

**MR2 – A.** Words in the text are not a reliable signal. Use `stop_reason`. *(Task 1.1)*

**MR3 – D.** In a hub-and-spoke design, all communication goes through the coordinator. *(Task 1.2)*

**MR4 – B.** Subagents have an isolated context. *(Task 1.3)*

**MR5 – B.** The `Task` tool starts subagents. *(Task 1.3)*

**MR6 – D.** Calls in one response run in parallel. *(Task 1.3)*

**MR7 – C.** Prompts have a failure rate that is not zero. *(Task 1.4)*

**MR8 – A.** `PostToolUse` runs after the tool and before the model processes the result. *(Task 1.5)*

**MR9 – A.** The plan must change when new facts appear. *(Task 1.6)*

**MR10 – C.** `--resume` continues one session. `fork_session` creates branches. *(Task 1.7)*

**MR11 – A.** A summary without stale results gives a clean start. *(Task 1.7)*

**MR12 – D.** Correct the description first when selection is wrong. *(Task 2.1)*

**MR13 – C.** Add an error category, a retryable flag and a description. *(Task 2.2)*

**MR14 – B.** The other three types fail again until something changes. *(Task 2.2)*

**MR15 – A.** An access failure and an empty result are different. Report them differently. *(Task 2.2)*

**MR16 – D.** `"auto"` permits text. The object form forces one named tool. This is the guide's model; current models can reject forced use. *(Task 2.3)*

**MR17 – C.** Too many tools make each decision more complex. *(Task 2.3)*

**MR18 – B.** `~/.claude.json` is for personal and experimental servers. *(Task 2.4)*

**MR19 – B.** Grep searches content. Glob matches paths. *(Task 2.5)*

**MR20 – A.** Read the full file and write it with the change. *(Task 2.5)*

**MR21 – A.** User-level files are not in version control. *(Task 3.1)*

**MR22 – D.** Use it first when behavior is not consistent. *(Task 3.1)*

**MR23 – D.** Preference: `CLAUDE.md`. Prohibition: permission rule. Each-time action: hook. *(Task 3.1)*

**MR24 – C.** The output of the skill does not fill the main conversation. *(Task 3.2)*

**MR25 – B.** The value is a list of glob patterns. *(Task 3.3)*

**MR26 – C.** Plan mode is for large changes with more than one possible approach. *(Task 3.4)*

**MR27 – B.** `-p` is the short form of `--print`. *(Task 3.6)*

**MR28 – C.** `--max-turns` limits the turns, not the cost directly. *(Task 3.6)*

**MR29 – D.** Name the categories to report and to skip. *(Task 4.1)*

**MR30 – C.** The structure is correct, but the value can still be wrong. *(Task 4.3)*

**MR31 – A.** A required field makes the model invent a value. *(Task 4.3)*

**MR32 – D.** Do not use it for work that blocks a person. *(Task 4.5)*

**MR33 – B.** The first session keeps its reasoning and does not question it. *(Task 4.6)*

**MR34 – B.** Repeated summaries lose exact values. *(Task 5.1)*

**MR35 – A.** Sentiment and self-reported confidence are not reliable signals. *(Task 5.2)*
