---
title: Mock exam 2
code: M2
minutes: 120
description: Full exam format: 60 questions, 4 scenarios. Includes the CI and developer productivity scenarios.
---
# SET F (mock exam 2, CCAR-F guide v1.2)

Original practice questions. They follow the domains and task statements of the CCAR-F exam guide v1.2 (December 2026).

### D1 Agentic Architecture & Orchestration

**F1.** *Scenario: Multi-agent research system.* Subagents send messages directly to each other. Errors are difficult to trace, and some findings are lost. Which architecture corrects this? #core
- A. Merge all subagents into one agent
- B. Let the synthesis agent write the log
- C. Give each subagent a copy of all messages from the other subagents
- D. Send all communication through the coordinator

**F2.** *Scenario: Multi-agent research system.* The coordinator sends search results to the synthesis agent as one long text. The report then has claims with incorrect sources. What should the coordinator send?
- A. A shorter version of the same text
- B. Structured items that separate the content from the URL, document name and page
- C. Only the list of URLs
- D. The same text, with a request to be careful and to check each source two times

**F3.** *Scenario: Multi-agent research system.* Which three parts does an `AgentDefinition` configure for a subagent type?
- A. Price, latency and region
- B. Conversation history, cache and retry count
- C. Description, system prompt and tool restrictions
- D. Session name, memory file and API key

**F4.** *Scenario: Multi-agent research system.* The question is open: "Why did demand for this product fall?" The next steps depend on each finding. Which decomposition is correct? #core
- A. A dynamic plan that creates new subtasks from the findings
- B. One prompt that asks for the full answer
- C. Ten parallel copies of the same search
- D. A fixed chain of four prompts: collect data, compare, explain and summarize

**F5.** *Scenario: Multi-agent research system.* Each report goes through the same steps: outline, draft, citation check, format. Which pattern is best?
- A. Dynamic decomposition, so that the coordinator can select new steps for each report
- B. One long prompt with all steps
- C. A new agent team for each report
- D. Prompt chaining with one focused step at a time

**F6.** *Scenario: Multi-agent research system.* Two outlines come from the same completed research. You want to develop both without a mix of the two. What should you use?
- A. `--resume`, two times in the same session, first for one outline and then for the other
- B. Two new sessions without the research
- C. `fork_session`, to create two branches from the shared baseline
- D. `/compact`, before each outline

**F7.** *Scenario: Multi-agent research system.* A developer stops the agent after 10 iterations, because "it is usually complete by then". What is the problem?
- A. Agents cannot run for more than five iterations
- B. The cap prevents parallel tool calls
- C. Ten iterations use too many tokens in all cases, so the cap must be five or less
- D. The cap can stop unfinished work; `stop_reason` must be the primary stop signal

### D2 Tool Design & MCP Integration

**F8.** *Scenario: Multi-agent research system.* A search subagent gets a timeout. What should it do first? #core
- A. Stop all other subagents
- B. Try a local recovery, such as a limited retry
- C. Return an empty list
- D. Send the error to the user

**F9.** *Scenario: Multi-agent research system.* The synthesis agent must verify simple facts very often. Each check goes through the coordinator and is slow. What is the best change?
- A. Let it skip the checks
- B. Remove the coordinator
- C. Give it all search tools, so that it does not depend on the coordinator for its work
- D. Give it one limited `check_fact` tool, and keep complex research with the coordinator

**F10.** *Scenario: Multi-agent research system.* Your team needs access to a common issue tracker. A maintained community MCP server exists. What should you do?
- A. Use a shell script for each query
- B. Write a custom server to control each detail
- C. Paste the issues into the prompt
- D. Use the community server

### D5 Context Management & Reliability

**F11.** *Scenario: Multi-agent research system.* The synthesis agent gets 12 long findings. It often ignores numbers 5 to 8. What is the best correction? #core
- A. Increase the length of each finding, so that the model has more details about each number
- B. Put the most important findings in the middle
- C. Put a summary of the key findings at the start and use section headers
- D. Send the findings in random order

**F12.** *Scenario: Multi-agent research system.* The synthesis agent has a small context budget. The subagents send full reasoning chains. What should you change?
- A. The coordinator deletes every second paragraph of each finding before it starts the synthesis
- B. The subagents return key facts, citations and relevance scores as structured data
- C. The synthesis agent reads only the first finding
- D. The subagents send their reasoning in two messages

**F13.** *Scenario: Multi-agent research system.* A subagent reports only "search unavailable". Which reply would help the coordinator most? #core
- A. A number from 1 to 10 for the severity
- B. The same text with a time stamp
- C. A stack trace of the search library
- D. Failure type, attempted query, partial results and possible alternatives

**F14.** *Scenario: Multi-agent research system.* One source gives a market value of $4 billion, and another gives $6 billion. The first is from 2021, the second from 2026. Which field prevents a false "contradiction"?
- A. The name of the subagent
- B. The length of the excerpt
- C. The number of pages
- D. The publication or data collection date

**F15.** *Scenario: Multi-agent research system.* A report mixes well-supported findings with findings that experts dispute. How should you structure it?
- A. Use separate sections for established and contested findings, with the source of each
- B. Show only the average opinion
- C. Put all findings in one table with the same format, so that the reader can compare them easily
- D. Remove the contested findings

### D2 Tool Design & MCP Integration

**F16.** *Scenario: Developer productivity tools.* An engineer asks: "Where do we call `parseInvoice`?" Which built-in tool should the agent use first? #core
- A. Glob
- B. Read
- C. Grep
- D. Write

**F17.** *Scenario: Developer productivity tools.* The agent needs a list of all files with names that end in `.config.ts`. Which tool is correct?
- A. Glob with `**/*.config.ts`
- B. Grep for "config"
- C. Edit with a pattern
- D. Read on the root directory

**F18.** *Scenario: Developer productivity tools.* Edit fails because the target text occurs six times in the file. What is the reliable alternative? #core
- A. Delete the file and create a new one from the text that is in the context
- B. Run Edit again with the same text
- C. Read the file, then use Write with the changed content
- D. Use Glob to find the text

**F19.** *Scenario: Developer productivity tools.* The agent must understand an unfamiliar repository with 3,000 files. Which start is best?
- A. Read the files in alphabetical order
- B. Use Grep to find the entry points, then Read to follow the imports
- C. Write a summary before the first search
- D. Read all 3,000 files first, so that no important information is missing

**F20.** *Scenario: Developer productivity tools.* The agent uses Grep for code questions, although a connected MCP tool gives better semantic results. What should you change first? #core
- A. Move the MCP server to `~/.claude.json`
- B. Tell each engineer to ask for the MCP tool by its name in every question
- C. Remove Grep from the agent
- D. Improve the MCP tool description with its abilities and outputs

### D1 Agentic Architecture & Orchestration

**F21.** *Scenario: Developer productivity tools.* Yesterday you analyzed 30 files in a named session. Today two of these files changed. What should you do? #core
- A. Resume the session and tell the agent which two files changed
- B. Start a new session and analyze all 30 files again from the beginning
- C. Fork the session and compare the branches
- D. Resume the session and say nothing

**F22.** *Scenario: Developer productivity tools.* You want to continue the investigation with the name `auth-refactor` in a new terminal. Which command option do you use?
- A. `--print auth-refactor`
- B. `--resume auth-refactor`
- C. `--append-system-prompt auth-refactor`
- D. `--json-schema auth-refactor`

**F23.** *Scenario: Developer productivity tools.* The task is: "Add good tests to this legacy codebase." What should the agent do first? #core
- A. Map the structure and find the high-impact areas, then make a priority plan
- B. Write tests for all files in alphabetical order, until the coverage tool shows 100%
- C. Write one large test for the full application
- D. Ask the engineer for a list of all functions

**F24.** *Scenario: Developer productivity tools.* The agent must never run a command that deletes a production table. Which control gives certainty?
- A. A sentence in the system prompt that gives the names of all production tables
- B. A few-shot example of a safe command
- C. A lower number of iterations
- D. A hook that checks each outgoing command and blocks this type

**F25.** *Scenario: Developer productivity tools.* The main agent found that the repository uses a custom build tool. The test subagent uses the wrong build command. What is the correction?
- A. Put the build information in the subagent's prompt
- B. Give the subagent more iterations
- C. Rename the build tool
- D. Wait until the subagent finds the information in the memory that it shares with the main agent

**F26.** *Scenario: Developer productivity tools.* A coordinator starts a documentation subagent, a test subagent and a security subagent for a change in one comment. What should you improve?
- A. Each subagent should have fewer tools
- B. The coordinator should analyze the request and start only the necessary subagents
- C. The security subagent should run first
- D. The three subagents should share one context

**F27.** *Scenario: Developer productivity tools.* The model requests two tools in one reply. The code runs both but returns only the first result. The next step is incorrect. What should the code do?
- A. Run only one tool in each session
- B. Ask the model to request the second tool again in the next step, with the same input
- C. End the loop after two tools
- D. Return the results of both tools before the next model step

### D3 Claude Code Configuration & Workflows

**F28.** *Scenario: Developer productivity tools.* An engineer asks for an exploration of a large module before a change. The search output fills the context. Which feature helps?
- A. The Explore subagent, which returns a summary
- B. A longer `CLAUDE.md`
- C. The `--print` flag
- D. The `argument-hint` option

**F29.** *Scenario: Developer productivity tools.* An engineer must add a cache in an area that nobody on the team knows well. Which technique finds hidden design questions before the code is written?
- A. The interview pattern: Claude asks questions first
- B. Test failures after each commit
- C. A longer list of style rules
- D. A skill with `context: fork`

**F30.** *Scenario: Developer productivity tools.* Three bugs in one function affect each other. A fourth bug is in a different service. How should you report them to Claude? #core
- A. All four bugs in one message, because Claude must always see all known problems
- B. The three related bugs in one message, and the fourth bug separately
- C. Each of the four bugs in a separate message
- D. Only the most important bug

### D3 Claude Code Configuration & Workflows

**F31.** *Scenario: Claude Code in continuous integration.* A CI job starts Claude Code, and the job waits until it reaches the time limit. No output appears. Which flag is missing? #core
- A. `--max-turns`
- B. `-p`
- C. `--resume`
- D. `--output-format json`

**F32.** *Scenario: Claude Code in continuous integration.* A script must post Claude's findings as comments on lines of a pull request. Which options give output that the script can parse reliably? #core
- A. `--output-format json` with `--json-schema`
- B. `--max-turns 1`
- C. `--append-system-prompt` with the text "return only valid JSON"
- D. `-p` only

**F33.** *Scenario: Claude Code in continuous integration.* A nightly run sometimes continues for hours and becomes expensive. Which options make Claude Code stop by itself?
- A. `--output-format` and `/compact`
- B. `--print` and `--resume`
- C. `--append-system-prompt` with a time limit, and `--json-schema`
- D. `--max-turns` and `--max-budget-usd`

**F34.** *Scenario: Claude Code in continuous integration.* You want to keep Claude Code's default behavior in CI and add two company rules. Which flag is correct?
- A. `--max-turns`
- B. `--json-schema`
- C. `--system-prompt`
- D. `--append-system-prompt`

**F35.** *Scenario: Claude Code in continuous integration.* You want instructions that apply to automated code review but not to normal development sessions. Where should you put them?
- A. In `~/.claude/CLAUDE.md`
- B. In the root `CLAUDE.md`
- C. In `REVIEW.md`
- D. In `.mcp.json`

**F36.** *Scenario: Claude Code in continuous integration.* After each new commit, the review posts the same comments again. What is the best correction? #core
- A. Limit the review to three comments
- B. Run the review only on the first commit
- C. Give the earlier findings to Claude and ask only for new or open problems
- D. Delete all old comments before each run, so that only one copy of each comment is visible

**F37.** *Scenario: Claude Code in continuous integration.* Generated tests often repeat cases that already exist. What information does Claude need?
- A. The deployment configuration
- B. The list of all developers
- C. A higher budget
- D. The existing test files

**F38.** *Scenario: Claude Code in continuous integration.* Generated tests ignore the shared fixtures of the team. Where should you document the fixtures for Claude Code in CI?
- A. In `~/.claude/CLAUDE.md` of one developer
- B. In the CI log
- C. In the project `CLAUDE.md`
- D. In the commit message

**F39.** *Scenario: Claude Code in continuous integration.* The team wants one shared `/release-check` command for all members. Where should the file be?
- A. In the root `README.md`
- B. In `.claude/commands/` in the repository
- C. In the CI server's home directory
- D. In `~/.claude/commands/` of the team lead

### D4 Prompt Engineering & Structured Output

**F40.** *Scenario: Claude Code in continuous integration.* Developers now ignore all review comments, because the "comment style" category is often wrong. What should you do first? #core
- A. Disable this category temporarily and improve its prompt
- B. Add more categories
- C. Add "be conservative" to the prompt
- D. Ask the developers to read all comments and to mark each incorrect comment

**F41.** *Scenario: Claude Code in continuous integration.* Claude gives the severity "high" to different types of problems on different days. How can you get consistent levels?
- A. Calculate the average of three runs
- B. Use only one severity level
- C. Tell Claude to be consistent with the levels of the last review
- D. Define each level with criteria and a code example

**F42.** *Scenario: Claude Code in continuous integration.* Two jobs use Claude: a check that blocks each merge, and a weekly dependency audit. Which jobs should move to the Message Batches API? #core
- A. Both jobs
- B. None of them
- C. Only the weekly audit
- D. Only the merge check

**F43.** *Scenario: Claude Code in continuous integration.* One review pass on 22 files gives detailed comments for some files and misses clear bugs in others. Which design is best? #core
- A. Three single passes, and report only the common findings
- B. One pass for each file, then one pass for the data flow between files
- C. The same single pass, with a longer prompt that tells Claude to give equal attention to all files
- D. A limit of five files in each pull request

**F44.** *Scenario: Claude Code in continuous integration.* You want to learn which code patterns cause the comments that developers dismiss. What should each finding contain?
- A. A longer explanation of the problem
- B. The name of the developer
- C. The time of the review
- D. A `detected_pattern` field

### D1 Agentic Architecture & Orchestration

**F45.** *Scenario: Claude Code in continuous integration.* The CI agent must never change files in `infra/`. A prompt rule failed one time. What is the correct solution?
- A. A hook that blocks write calls to `infra/`
- B. The same rule at the start and at the end of the prompt
- C. A review of `infra/` each month
- D. A subagent that remembers the rule

### D4 Prompt Engineering & Structured Output

**F46.** *Scenario: Structured data extraction.* Reports show measurements in tables, in sentences and in footnotes. Extraction from footnotes often returns null. What is the best improvement? #core
- A. Make the measurement field required, so that the model must search the full document
- B. Remove all footnotes before the extraction
- C. Add few-shot examples that show correct extraction from each layout
- D. Retry each null value five times

**F47.** *Scenario: Structured data extraction.* A form can have an answer that nobody can read. Reviewers must see these cases. Which schema design is best?
- A. No field for the answer
- B. An enum with the value `"unclear"`
- C. A required text field without an enum
- D. A boolean field with the default `false`

**F48.** *Scenario: Structured data extraction.* A strict schema accepts all outputs, but amounts sometimes appear in the wrong field. What does this show? #core
- A. Schemas prevent syntax errors, but you must also validate the meaning
- B. The schema needs more required fields, so that each amount has only one possible position
- C. The model needs a larger context window
- D. Tool use is less reliable than JSON in the prompt

**F49.** *Scenario: Structured data extraction.* Source documents write countries as "UK", "U.K." and "Great Britain". The output is valid but not consistent. What should you add?
- A. A higher number of retries
- B. A second schema without types
- C. Normalization rules in the prompt, together with the strict schema
- D. A free text field for the country, so that the model can write the name as it is in the document

**F50.** *Scenario: Structured data extraction.* Which of these problems can a retry with error feedback correct? #core
- A. The date is only in a different document that was not sent
- B. The model returned the date in the wrong format
- C. The customer never gave a date
- D. The page with the date is missing from the scan, and the file name shows no date

**F51.** *Scenario: Structured data extraction.* Two pages of the same contract show different end dates. What should the extraction return?
- A. The later date, because the most recent page is normally correct
- B. Null, without a comment
- C. Both values and `conflict_detected: true`
- D. The date from the first page

**F52.** *Scenario: Structured data extraction.* The SLA is 30 hours. Batches can take up to 24 hours. What is the longest safe interval between batch submissions?
- A. 30 hours
- B. 6 hours
- C. 12 hours
- D. 24 hours

### D5 Context Management & Reliability

**F53.** *Scenario: Structured data extraction.* Reviewers have time for only 5% of the documents. Which documents should they get first? #core
- A. Documents with low field confidence or contradictory sources
- B. The first documents of each day, because errors occur most often after a new start
- C. The longest documents
- D. Documents from new customers only

**F54.** *Scenario: Structured data extraction.* Invoices have 99% accuracy, and handwritten receipts have 71%. The total is 96%. What should the team do?
- A. Report only the total
- B. Automate both document types, because the total accuracy is above the 95% target
- C. Automate the invoices, and keep human review for the receipts
- D. Review all documents again

**F55.** *Scenario: Structured data extraction.* A long extraction run stops when the server fails. The team must start again from zero. Which design prevents this?
- A. A longer system prompt
- B. Each agent exports its state, and the coordinator loads a manifest when it resumes
- C. A larger context window
- D. One agent that does all the work

**F56.** *Scenario: Structured data extraction.* A lookup tool returns 45 fields for each supplier, but the task needs 4. After 30 lookups, the context is full. What is the best correction?
- A. Keep only the 4 useful fields before the result goes into the context
- B. Add a tool that returns 60 fields
- C. Do fewer lookups
- D. Summarize the full context after each lookup

### D1 Agentic Architecture & Orchestration

**F57.** *Scenario: Structured data extraction.* Extracted data must pass a bank account check before `create_payment` runs. In 1% of cases, the agent skips the check. What should you do?
- A. Add the word "IMPORTANT" to the instruction and explain the risk of a skipped check
- B. Use a faster check
- C. Block `create_payment` in code until the check returns a success result
- D. Run the check after the payment

### D2 Tool Design & MCP Integration

**F58.** *Scenario: Structured data extraction.* The tool `read_file` fails for large files, and the agent does not know why. What should the description contain?
- A. The input format, the size limit and an example
- B. The source code of the tool
- C. A request to use the tool carefully
- D. The name of the developer

**F59.** *Scenario: Structured data extraction.* A supplier is on a block list, so `create_supplier` refuses the request. How should the tool report this? #core
- A. Category "transient", `isRetryable: true`
- B. Category "business", `isRetryable: false`, and an explanation for the user
- C. An exception without text
- D. A successful result with an empty supplier record, so that the agent can continue its work

**F60.** *Scenario: Structured data extraction.* The MCP server for the document archive needs a token. The team shares the configuration in Git. How should you store the token?
- A. In the description of the tool
- B. As plain text in `.mcp.json`
- C. As `${ARCHIVE_TOKEN}` in `.mcp.json`, with the value in the environment
- D. In the root `CLAUDE.md`

# ANSWER KEY & REASONING

**F1 – D.** In a hub-and-spoke design, the coordinator controls routing and error handling. It also gives one place for observability. *(Task 1.2)*

**F2 – B.** Separate fields for content and metadata preserve the attribution when context goes from one agent to another. *(Task 1.3)*

**F3 – C.** The definition describes the subagent, gives its system prompt and limits its tools. It does not pass the parent's history. *(Task 1.3)*

**F4 – A.** Open investigations need adaptive decomposition. A fixed chain is for work with steps that you know before the start. *(Task 1.6)*

**F5 – D.** The steps are predictable, so a fixed sequence is simple and reliable. Dynamic planning adds cost and variation. *(Task 1.6)*

**F6 – C.** A fork keeps the shared analysis and makes the branches independent. New sessions would lose the research. *(Task 1.7)*

**F7 – D.** An iteration cap is acceptable as a safety limit, but not as the primary stop mechanism. *(Task 1.1)*

**F8 – B.** A subagent corrects transient failures locally. It sends the error to the coordinator only when the recovery fails. *(Task 2.2)*

**F9 – D.** A scoped cross-role tool is acceptable for a frequent, simple need. Full search tools would cause misuse. *(Task 2.3)*

**F10 – D.** Use community servers for standard integrations. Keep custom servers for workflows that only your team has. *(Task 2.4)*

**F11 – C.** Models process the start and the end of long inputs more reliably than the middle. A summary at the start and clear headers decrease this effect. *(Task 5.1)*

**F12 – B.** Correct the source: the upstream agents should return compact, structured data in place of verbose content. *(Task 5.1)*

**F13 – D.** Structured error context lets the coordinator select a recovery: retry, use a different source, or continue with a noted gap. *(Task 5.3)*

**F14 – D.** A date shows that the values describe different times. Without it, a time difference looks like a contradiction. *(Task 5.6)*

**F15 – A.** The reader must see which findings are certain. Separate sections keep this information and the original source descriptions. *(Task 5.6)*

**F16 – C.** Grep searches the content of files. Glob finds files by name or path, not by content. *(Task 2.5)*

**F17 – A.** Glob matches file paths. Grep for "config" would also find each file that contains this word. *(Task 2.5)*

**F18 – C.** Edit needs a unique match. Read plus Write is the reliable fallback when no unique text is available. *(Task 2.5)*

**F19 – B.** Understanding must grow in steps. To read all files first fills the context with irrelevant text. *(Task 2.5)*

**F20 – D.** Claude selects tools from their descriptions. A weak MCP description makes the built-in tool look better. *(Task 2.4)*

**F21 – A.** Most of the context is still valid. If you name the changed files, the agent analyzes only these files again. *(Task 1.7)*

**F22 – B.** `--resume` with the session name continues a specific earlier conversation. *(Task 1.7)*

**F23 – A.** An open task needs a map and priorities first. The plan then changes when the agent finds dependencies. *(Task 1.6)*

**F24 – D.** A hook runs in code for each call. A prompt and examples decrease the risk but do not remove it. *(Task 1.5)*

**F25 – A.** Subagents do not inherit the parent's context and do not share memory. Necessary facts must be in the prompt. *(Task 1.3)*

**F26 – B.** The coordinator selects subagents from the complexity of the request. The full pipeline is not always necessary. *(Task 1.2)*

**F27 – D.** The loop must run the requested tools and return their results, so that the model can reason about the next action. *(Task 1.1)*

**F28 – A.** The Explore subagent keeps the verbose discovery output in its own context and returns only a summary. *(Task 3.4)*

**F29 – A.** The interview pattern finds points such as cache invalidation and failure modes before the implementation. *(Task 3.5)*

**F30 – B.** Problems that interact need one detailed message. Independent problems can be corrected one at a time. *(Task 3.5)*

**F31 – B.** `-p` (or `--print`) runs Claude Code without interactive input. Without it, the job waits for a user. *(Task 3.6)*

**F32 – A.** The two flags enforce a structure. A request in the prompt does not guarantee it. *(Task 3.6)*

**F33 – D.** One option limits the number of agentic turns, and the other limits the cost of the run. *(Task 3.6)*

**F34 – D.** `--append-system-prompt` adds to the default prompt. `--system-prompt` replaces it. *(Task 3.6)*

**F35 – C.** `REVIEW.md` contains repository instructions for code review only. `CLAUDE.md` applies to all sessions. *(Task 3.6)*

**F36 – C.** With the earlier findings in the context, Claude can skip the problems that it already reported. *(Task 3.6)*

**F37 – D.** If Claude sees the current tests, it does not suggest scenarios that they already cover. *(Task 3.6)*

**F38 – C.** `CLAUDE.md` gives project context to a Claude Code run in CI. A user-level file is not available there. *(Task 3.1)*

**F39 – B.** Commands in the project directory are shared through version control. Commands in the home directory are personal. *(Task 3.2)*

**F40 – A.** One category with many false positives decreases trust in the good categories. Remove it until its prompt is better. *(Task 4.1)*

**F41 – D.** Explicit criteria with concrete examples give consistent classification. *(Task 4.1)*

**F42 – C.** Batches can take up to 24 hours and have no latency guarantee. This is acceptable for the audit but not for a check that blocks developers. *(Task 4.5)*

**F43 – B.** Separate passes prevent attention dilution. The integration pass finds the problems between files. *(Task 4.6)*

**F44 – D.** The field lets you group the dismissed findings by pattern and improve the prompt for these patterns. *(Task 4.4)*

**F45 – A.** A requirement that must always hold needs deterministic enforcement, not a stronger prompt. *(Task 1.5)*

**F46 – C.** Examples with different layouts teach the model where the value can be. A required field would cause invented values. *(Task 4.2)*

**F47 – B.** `"unclear"` lets the model report ambiguity honestly and makes the cases easy to find. *(Task 4.3)*

**F48 – A.** A value in the wrong field is a semantic error. Only a semantic check, for example with Pydantic, can find it. *(Task 4.3)*

**F49 – C.** A schema controls the structure. Format rules in the prompt control how the model writes the values. *(Task 4.3)*

**F50 – B.** Retries correct format and structure errors. They cannot find information that is not in the source. *(Task 4.4)*

**F51 – C.** A flag makes the inconsistent source visible, so that a person or a later step can decide. *(Task 4.4)*

**F52 – B.** A document can wait for one full interval and then 24 hours for the batch. 6 + 24 = 30 hours. *(Task 4.5)*

**F53 – A.** Limited review time must go to the results with the highest probability of error. *(Task 5.5)*

**F54 – C.** Look at each segment. The good total hides the poor result for receipts. *(Task 5.5)*

**F55 – B.** Structured state in a known location permits crash recovery without a new start. *(Task 5.4)*

**F56 – A.** Trim verbose tool results before they accumulate. Later summaries can lose exact values. *(Task 5.1)*

**F57 – C.** The order of steps in a financial operation needs a programmatic prerequisite. *(Task 1.4)*

**F58 – A.** Good descriptions include input formats, examples, edge cases and limits. *(Task 2.1)*

**F59 – B.** A policy violation does not change after a retry. The explanation lets the agent tell the user why. *(Task 2.2)*

**F60 – C.** Environment variable expansion lets the team share the configuration without the secret. *(Task 2.4)*
