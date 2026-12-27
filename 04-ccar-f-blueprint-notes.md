# CCAR-F blueprint notes (exam guide v1.2)

> 🏠 [[claude-architect-exam-prep/Architect Exam Prep|Architect index]] · [[claude-architect-exam-prep/01-full-study-notes|Course notes (C1–C10)]] · [[claude-architect-exam-prep/03-practice-exams|Course practice]]

These notes follow the official **CCAR-F exam guide, version 1.2, effective December 2026**. Read these notes first. The course notes (C1–C10) give background, but they do not follow the exam blueprint.

Source: [official guide (PDF)](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf), read on 2026-12-27.

## Exam facts

| Item | Value |
|---|---|
| Questions | 60, scenario-based multiple choice |
| Scenarios | 4 in each exam, from a bank of 6 |
| Time | 120 minutes (2 minutes for each question) |
| Pass score | 720 on a scale of 100–1,000 |
| Fee and validity | $125, valid for 12 months |
| Retake wait | 14 days, then 30 days, then 90 days. Maximum 4 attempts in 12 months |

| Domain | Weight | Questions in our mocks |
|---|:-:|:-:|
| D1 Agentic Architecture & Orchestration | 27% | 16 |
| D2 Tool Design & MCP Integration | 18% | 11 |
| D3 Claude Code Configuration & Workflows | 20% | 12 |
| D4 Prompt Engineering & Structured Output | 20% | 12 |
| D5 Context Management & Reliability | 15% | 9 |

The six scenarios: customer support agent, code generation with Claude Code, multi-agent research system, developer productivity tools, Claude Code in CI, structured data extraction.

> **Guide and product can be different.** The guide tests `tool_choice: "any"` and forced tool selection. The documentation for current models (for example Sonnet 5.6) says to use only `auto` or `none`. Learn the guide's version for the exam. Use the [current documentation](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide) for real code.

## Five rules that answer many questions

1. **A rule must always hold?** Use code: a hook, a prerequisite gate or a permission rule. A prompt can fail.
2. **A tool is chosen wrongly?** Correct the tool description first.
3. **A subagent does not know something?** Put the information in its prompt. It inherits nothing.
4. **A tool failed?** Return structured error data. Do not return an empty success, and do not stop the whole workflow.
5. **A review misses problems?** Use a separate Claude instance, or divide the review into passes.

---

## D1 Agentic Architecture & Orchestration (27%)

**1.1 Agentic loop**
- Send the request. Read `stop_reason`. If it is `"tool_use"`, run the tools, add the results to the history, and send again. If it is `"end_turn"`, stop.
- Claude selects the next tool from the context. This is different from a fixed decision tree.
- Do not use these as the main stop signal: words in the text, the presence of assistant text, or an iteration cap.

**1.2 Coordinator and subagents**
- Hub and spoke: all communication goes through the coordinator. This gives one place for observability, errors and information control.
- The coordinator divides the work, selects only the subagents that the query needs, and combines the results.
- If the coordinator divides a broad topic too narrowly, the report has gaps although each subagent does its task correctly.
- Give each subagent a different subtopic or source type. Let the coordinator check the synthesis for gaps and send more specific queries.

**1.3 Start subagents and pass context**
- The `Task` tool starts a subagent. The coordinator's `allowedTools` must include `"Task"`.
- `AgentDefinition` sets the description, the system prompt and the permitted tools for each subagent type.
- Put the full findings of earlier agents in the prompt. Keep content and metadata (URL, document, page) in separate fields.
- For parallel work, put several `Task` calls in **one** coordinator response.
- Give goals and quality criteria, not step-by-step procedures.

**1.4 Enforcement and handoff**
- Block a later tool until the necessary step is complete. Example: no refund before the customer ID is verified.
- Divide a message with many problems into separate items. Investigate them in parallel, then give one answer.
- A handoff to a person must contain the customer ID, root cause, amount and recommended action. The person cannot see the conversation.

**1.5 Agent SDK hooks**
- `PostToolUse` can change a tool result before the model reads it. Example: convert Unix time and ISO 8601 to one format.
- A hook on the outgoing tool call can block a policy violation and send the case to a person.

**1.6 Divide the work**
- Known steps: use prompt chaining (a fixed sequence).
- Unknown steps: use dynamic decomposition. Map the structure, find the important areas, then change the plan as you learn.
- Large review: one pass for each file, then one pass across the files.

**1.7 Sessions**
- `--resume <session-name>` continues a named session.
- `fork_session` makes independent branches from one shared baseline.
- Files changed? Tell the resumed session which files changed.
- Old tool results are stale? Start a new session with a structured summary.

---

## D2 Tool Design & MCP Integration (18%)

**2.1 Tool descriptions**
- The description is the main signal for tool selection. Include input formats, example queries, edge cases, and when to use a different tool.
- Rename or divide tools that overlap. One general tool can become three specific tools.
- Keywords in the system prompt can pull Claude to the wrong tool. Check them too.

**2.2 Structured errors**
- MCP tools report a failure with the `isError` flag.
- Return `errorCategory`, `isRetryable` and a readable description.

| Category | Example | Retry? |
|---|---|:-:|
| Transient | timeout, service not available | Yes |
| Validation | incorrect input | No, correct the input first |
| Business | policy violation | No, explain it to the user |
| Permission | access denied | No |

- An access failure is not an empty result. "No matches" is a successful query.
- A subagent tries local recovery first. It sends up only the errors that it cannot correct, with partial results and what it tried.

**2.3 Tool distribution and `tool_choice`**
- Too many tools make selection worse. The guide compares 18 tools with 4–5.
- Give each agent only the tools for its role. Add one limited cross-role tool only for a frequent need.
- `"auto"`: Claude can answer with text. `"any"`: Claude must call some tool. `{"type": "tool", "name": "..."}`: Claude must call that tool.

**2.4 MCP servers**
- Team server: `.mcp.json` in the project. Personal or experimental server: `~/.claude.json`.
- Put secrets in environment variables: `${GITHUB_TOKEN}`.
- Tools from all configured servers are found at connection time and are available together.
- MCP **resources** show a catalog (issues, documents, schemas), so Claude makes fewer exploratory calls.
- Use a community server for a standard integration. Write a custom server only for a team-specific workflow.
- If Claude uses Grep in place of a better MCP tool, improve the MCP tool description.

**2.5 Built-in tools**

| Need | Tool |
|---|---|
| Search text in files | Grep |
| Find files by name or pattern | Glob |
| Change a unique piece of text | Edit |
| Edit fails because the text is not unique | Read, then Write |

- Learn a codebase in steps: Grep for entry points, then Read to follow the imports. Do not read all files first.

---

## D3 Claude Code Configuration & Workflows (20%)

**3.1 CLAUDE.md hierarchy**
- User: `~/.claude/CLAUDE.md` (only you). Project: root `CLAUDE.md` or `.claude/CLAUDE.md` (shared). Directory: `CLAUDE.md` in a subdirectory.
- `@import` includes other files. `.claude/rules/` holds topic files.
- `/memory` shows which memory files are loaded. Use it first when behavior is not consistent.
- Preference: CLAUDE.md. Prohibition: permission rule. Action that must run each time: hook.

**3.2 Commands and skills**
- Shared commands: `.claude/commands/`. Personal commands: `~/.claude/commands/`.
- Skills: `.claude/skills/<name>/SKILL.md`. Personal variant: `~/.claude/skills/` with a different name.
- `context: fork` runs the skill in an isolated subagent. `allowed-tools` limits its tools. `argument-hint` asks for parameters.
- Skill: on demand, for one task. CLAUDE.md: always loaded, for general standards.

**3.3 Path-specific rules**
- A file in `.claude/rules/` with `paths:` in the YAML frontmatter loads only for matching files.
- Use a glob such as `**/*.test.tsx` when the files are in many directories. A directory CLAUDE.md cannot do this well.

**3.4 Plan mode or direct execution**
- Plan mode: large changes, many files, more than one good approach, architecture decisions.
- Direct execution: a small change with a clear scope.
- The Explore subagent keeps long discovery output out of the main context.

**3.5 Iterative refinement**
- Prose gives inconsistent results? Give 2–3 input/output examples.
- Write tests first. Then give the failures to Claude.
- Interview pattern: let Claude ask questions before it implements in an unfamiliar area.
- Problems that affect each other: send them in one message. Independent problems: correct them one at a time.

**3.6 Claude Code in CI**

| Flag or file | Purpose |
|---|---|
| `-p` / `--print` | Non-interactive run |
| `--output-format json` + `--json-schema` | Structured output for PR comments |
| `--max-turns` | Limit of agentic turns |
| `--max-budget-usd` | Limit of cost |
| `--system-prompt` | Replaces the default system prompt |
| `--append-system-prompt` | Adds to the default system prompt |
| `REVIEW.md` | Instructions for code review only |

- Use a separate instance to review generated code.
- For a second review, give the earlier findings and ask only for new or open problems.
- Give the existing tests, so Claude does not suggest duplicates.

---

## D4 Prompt Engineering & Structured Output (20%)

**4.1 Explicit criteria**
- "Be conservative" and "only high confidence" do not improve precision. State which problems to report and which to skip.
- A category with many false positives makes developers ignore all categories. Disable it temporarily while you improve its prompt.
- Define each severity level with a code example.

**4.2 Few-shot examples**
- Use 2–4 examples for the ambiguous cases. Show the reason for the choice.
- Good examples help Claude with new patterns. They also reduce invented values and empty fields in extraction.

**4.3 Structured output with tool use**
- `tool_use` with a JSON schema removes **syntax** errors. It does not remove **semantic** errors, such as a total that does not match its lines.
- Make a field optional or nullable when the document possibly does not contain it. A required field makes Claude invent a value.
- Use the enum value `"unclear"` for ambiguous cases, and `"other"` plus a detail field for new categories.

**4.4 Validation and retry**
- On a retry, send the document, the failed extraction and the exact validation error.
- A retry corrects format and structure errors. It cannot find information that is not in the document.
- Extract `calculated_total` and `stated_total` to find differences. Use a `conflict_detected` boolean for inconsistent data.
- A `detected_pattern` field shows which code patterns developers dismiss.

**4.5 Message Batches API**
- 50% lower cost, up to 24 hours, no latency guarantee, no multi-turn tool calls in one request.
- Good for nightly and weekly work. Not for a check that blocks a merge.
- `custom_id` connects each result to its request. Send again only the failed items, after you correct the cause.
- Submission interval = SLA − 24 h. Example: a 30-hour SLA permits a 6-hour maximum interval, so 4-hour windows are safe.
- Test the prompt on a sample before you process a large volume.

**4.6 Review architecture**
- The session that wrote the code keeps its reasoning, so it does not question its own decisions. Use an independent instance.
- Divide a large review: local passes for each file, then an integration pass.
- Ask for a confidence value with each finding to route the reviews.

---

## D5 Context Management & Reliability (15%)

**5.1 Keep critical information**
- A summary can lose numbers, dates and promises. Keep them in a "case facts" block outside the summary.
- "Lost in the middle": put key findings at the start and use section headers.
- Keep only the useful fields of a tool result before it goes into the context.
- Tool definitions also use context.

**5.2 Escalation**
- Escalate when the customer asks for a person, when the policy has a gap or an exception, or when there is no progress.
- If the customer clearly asks for a person, escalate immediately. Do not investigate first.
- Sentiment and self-reported confidence are not reliable signals of difficulty.
- More than one customer matches? Ask for another identifier. Do not guess.

**5.3 Errors in multi-agent systems**
- Send the failure type, the query, the partial results and the alternatives to the coordinator.
- Two anti-patterns: hide the error as an empty success, or stop the full workflow for one failure.
- Show in the report which topics have gaps because a source was not available.

**5.4 Large codebases**
- Sign of context degradation: Claude talks about "typical patterns" and not about the classes that it found.
- Write key findings in a scratchpad file. Use subagents for long searches. Use `/compact` when the context is full of discovery output.
- Crash recovery: each agent exports its state to a known location. The coordinator loads a manifest when it resumes.

**5.5 Human review**
- A total accuracy of 97% can hide a bad document type or field. Measure each segment.
- Use stratified random samples of high-confidence results to find new errors.
- Calibrate field-level confidence with a labeled validation set. Then set the review thresholds.

**5.6 Provenance**
- Keep the link between each claim and its source (URL, document, excerpt) through every step.
- Two good sources disagree? Keep both values and show the source of each.
- Record the publication or collection date. A different date can explain a different value.
- Use the correct form: tables for financial data, prose for news, lists for technical findings.

---

## Not in the exam

The guide says that these topics are out of scope: fine-tuning, API authentication and billing, OAuth and key rotation, MCP server hosting, cloud provider configuration, model internals, RLHF, embedding and vector database details, computer use, vision, streaming, rate limits and price calculations, benchmarks, prompt caching details, and token counting.

Parts of the course notes (mainly C8, C9 and C10) are about these topics or about product and delivery subjects. Study them for work, not for this exam.
