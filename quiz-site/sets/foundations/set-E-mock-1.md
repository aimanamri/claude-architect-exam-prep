---
title: Mock exam 1
code: M1
minutes: 120
description: Full exam format: 60 questions, 4 scenarios, guide v1.2 domain weights.
---
# SET E (mock exam 1, CCAR-F guide v1.2)

Original practice questions. They follow the domains and task statements of the CCAR-F exam guide v1.2 (December 2026).

### D1 Agentic Architecture & Orchestration

**E1.** *Scenario: Customer support agent.* An agent loop stops when the reply contains the word "resolved". Some cases stop before the refund tool runs. Which change corrects the loop? #core
- A. Stop the loop after exactly five iterations
- B. Stop the loop when a reply contains assistant text
- C. Add "complete", "done" and "finished" to the list of stop words, and ignore upper and lower case
- D. Continue while `stop_reason` is `"tool_use"` and stop when it is `"end_turn"`

**E2.** *Scenario: Customer support agent.* The loop runs `lookup_order`, but the next reply says that no order data is available. The tool log shows a correct result. What is the most probable cause?
- A. The order tool needs a longer description with more example queries
- B. The code did not add the tool result to the conversation history
- C. The system prompt does not contain the order policy
- D. The model needs a higher `max_tokens` value

**E3.** *Scenario: Customer support agent.* Policy: the agent must confirm the customer's identity before it changes a delivery address. A strong prompt instruction works in 97% of cases. The legal team needs 100%. What should you do? #core
- A. Add four few-shot examples of correct verification
- B. Put the instruction at the start and at the end of the system prompt, and mark it as mandatory policy
- C. Ask the model to rate its confidence before each address change
- D. Add a gate in code that blocks `update_address` until identity verification returns successfully

**E4.** *Scenario: Customer support agent.* Three MCP tools return dates as Unix time, ISO 8601 and "DD/MM/YY". The agent compares the dates incorrectly. Which solution is best?
- A. Use a `PostToolUse` hook to convert all dates to one format before the model reads them
- B. Add a fourth tool that compares two dates
- C. List the three date formats in the system prompt and tell the model to convert them before each comparison
- D. Ask the user to confirm each date

**E5.** *Scenario: Customer support agent.* Refunds above $500 need a manager. The agent calls `process_refund` with $720. Which design is correct? #core
- A. A hook on the outgoing call blocks it and starts the manager escalation
- B. The tool description says "for refunds of $500 or less" and gives an example of a refused call
- C. A `PostToolUse` hook writes the refund to an audit log
- D. A nightly report shows all refunds above $500

**E6.** *Scenario: Customer support agent.* A customer writes: "My bill is wrong, my parcel is lost, and I want to close one of my two accounts." What should the agent do?
- A. Combine the items into one search query
- B. Divide the message into three items, investigate them in parallel, and give one combined answer
- C. Answer the first item completely, then ask the customer to open one new case for each of the other two items
- D. Escalate, because the message contains more than one problem

**E7.** *Scenario: Customer support agent.* Human agents receive escalated cases, but they ask the customer for the same details again. They cannot see the conversation. What should the agent send?
- A. The last message from the customer
- B. A link that says "see the transcript"
- C. A sentiment score, the conversation length and the names of all tools that the agent used
- D. A structured summary with customer ID, root cause, amount and recommended action

**E8.** *Scenario: Customer support agent.* A customer returns after two days. The saved session contains old order statuses. Which start is most reliable?
- A. Fork the session and compare the two branches
- B. Resume the session with a higher `max_tokens` value
- C. Start a new session with a structured summary, and get the order status again
- D. Resume the session with the saved tool results, because the full history is always more accurate

### D2 Tool Design & MCP Integration

**E9.** *Scenario: Customer support agent.* `get_account` ("Gets account data") and `get_subscription` ("Gets subscription data") are often confused. What should you do first? #core
- A. Move both tools to a different MCP server
- B. Force `get_account` on each first turn
- C. Add a small classifier model in front of the agent that selects the correct tool for each query
- D. Write descriptions with inputs, example queries, and when to use the other tool

**E10.** *Scenario: Customer support agent.* `process_refund` returns "Operation failed" for timeouts, incorrect IDs and policy violations. The agent retries all three. What is the best correction? #core
- A. Return `isError` with an error category, a retryable flag and a readable message
- B. Tell the agent in the prompt not to retry
- C. Return an empty result, so the agent continues
- D. Limit all retries to three attempts, with a longer wait time after each failed attempt

**E11.** *Scenario: Customer support agent.* `search_orders` runs correctly and finds no orders for the customer. What should the tool return?
- A. A successful result that shows zero matches
- B. An error with the category "validation"
- C. No tool result
- D. An error with `isRetryable: true`, so that the agent searches again

**E12.** *Scenario: Customer support agent.* You want the agent to call `get_customer` before all other tools in the first turn. Which API setting does the exam guide name for this?
- A. `tool_choice: "any"`
- B. `allowedTools: ["Task"]`
- C. `tool_choice: {"type": "tool", "name": "get_customer"}`
- D. `tool_choice: "auto"`

### D5 Context Management & Reliability

**E13.** *Scenario: Customer support agent.* A customer's first message is: "I want to talk to a person, not a bot." The problem looks simple. What should the agent do? #core
- A. Escalate immediately
- B. Investigate the problem first, then offer a solution, because the problem looks simple
- C. Measure the sentiment and escalate if it is negative
- D. Ask why the customer does not want the bot

**E14.** *Scenario: Customer support agent.* `get_customer` returns two customers named "Maria Silva". What should the agent do?
- A. Use the customer with the most recent order, because this is probably the correct person
- B. Ask the customer for one more identifier, such as an email address
- C. Escalate to a person
- D. Use the first result in the list

**E15.** *Scenario: Customer support agent.* After 40 turns, the agent says "a refund of about $200". The customer was promised $187.40 by 3 May. History is summarized every 10 turns. What is the best correction?
- A. Use a model with a larger context window, so that the summaries can contain more text from each turn
- B. Ask for longer summaries
- C. Summarize every 5 turns
- D. Keep amounts, dates and promises in a "case facts" block that is sent with each prompt

### D3 Claude Code Configuration & Workflows

**E16.** *Scenario: Code generation with Claude Code.* A new team member does not get the team's coding standards from Claude Code. All other members do. Where are the standards most probably stored? #core
- A. In the root `CLAUDE.md` of the repository
- B. In a `CLAUDE.md` in a subdirectory of the repository that the new member did not open
- C. In `~/.claude/CLAUDE.md` on the computers of the other members
- D. In `.claude/rules/` of the repository

**E17.** *Scenario: Code generation with Claude Code.* Claude Code follows a rule in one session and ignores it in the next. What should you do first?
- A. Move the rule to `~/.claude/CLAUDE.md`
- B. Write the rule in capital letters
- C. Start each session in plan mode, so that Claude reads all the rules again
- D. Run `/memory` to see which memory files are loaded

**E18.** *Scenario: Code generation with Claude Code.* A root `CLAUDE.md` has 700 lines about tests, API design and deployment. How should you organize it?
- A. Move all of it into one skill that each developer starts when it is necessary
- B. Divide it into topic files in `.claude/rules/`
- C. Delete the examples to make it shorter
- D. Copy the full file into each package

**E19.** *Scenario: Code generation with Claude Code.* Each package in a monorepo needs a different set of shared standards files. Which method avoids duplicate text?
- A. Paste the applicable standards into each package's `CLAUDE.md`, and update all copies when a standard changes
- B. Import all standards in the root `CLAUDE.md`
- C. Use `@import` in each package's `CLAUDE.md` to include the applicable files
- D. Tell each developer to paste the standards into the chat

**E20.** *Scenario: Code generation with Claude Code.* Three requirements: (1) prefer short functions, (2) never read `secrets/`, (3) run the formatter after each edit. Which mapping is correct? #core
- A. All three in `CLAUDE.md`, with the word "MUST" for (2) and (3)
- B. (1) hook, (2) `CLAUDE.md`, (3) permission rule
- C. (1) permission rule, (2) hook, (3) `CLAUDE.md`
- D. (1) `CLAUDE.md`, (2) permission rule, (3) hook

**E21.** *Scenario: Code generation with Claude Code.* A skill analyzes the full codebase and writes thousands of lines into the main conversation. Which frontmatter option solves this?
- A. `context: fork`
- B. `paths`
- C. `allowed-tools`
- D. `argument-hint`

**E22.** *Scenario: Code generation with Claude Code.* Developers start the `/migrate` skill without the table name, and the skill fails. Which change helps them at the time of use?
- A. Add `context: fork` to the frontmatter
- B. Add the table names to `CLAUDE.md`
- C. Move the skill to `~/.claude/skills/`
- D. Add `argument-hint` to the frontmatter

**E23.** *Scenario: Code generation with Claude Code.* You want a different version of a team skill for your own work. The team version must not change. What should you do?
- A. Edit the skill in `.claude/skills/` on your computer, and never commit this change
- B. Add an `if` condition with your name to the team skill
- C. Make a copy in `~/.claude/skills/` with a different name
- D. Put your version in the root `CLAUDE.md`

**E24.** *Scenario: Code generation with Claude Code.* SQL migration files are in 14 different directories. They need the same conventions. Which solution loads the conventions only when they are necessary? #core
- A. A file in `.claude/rules/` with `paths: ["**/*.sql"]`
- B. A section with the title "SQL migrations" in the root `CLAUDE.md`
- C. A file in `.claude/rules/` without frontmatter
- D. A `CLAUDE.md` in each of the 14 directories

**E25.** *Scenario: Code generation with Claude Code.* You must replace an authentication library that 60 files use. Two different integration methods are possible. How should you start? #core
- A. With a skill that replaces the import lines
- B. With direct execution and a longer prompt
- C. With direct execution, one file at a time, so that you can correct the method during the work
- D. In plan mode, to explore the code and compare the methods before any change

**E26.** *Scenario: Code generation with Claude Code.* A stack trace shows a missing null check in one function. What is the best way to correct it?
- A. Plan mode with a full architecture review of the module that contains the function
- B. Direct execution with the stack trace in the prompt
- C. An Explore subagent for the full repository
- D. A new rule file for null checks

**E27.** *Scenario: Code generation with Claude Code.* You described a data format in three different ways, but Claude's output still changes each time. What should you do next?
- A. Tell Claude that the output must always be the same, and repeat this in each message
- B. Write a longer description
- C. Run the prompt again and select the best result
- D. Give 2–3 concrete examples of input and output

### D4 Prompt Engineering & Structured Output

**E28.** *Scenario: Code generation with Claude Code.* Claude writes test names in four different styles. The instruction "use clear test names" does not help. Which change is most effective?
- A. Change the instruction to "always use very clear and consistent test names in the same style"
- B. Ask Claude to explain each test name
- C. Add examples of good test names for typical and ambiguous cases
- D. Rename the tests by hand after each run

**E29.** *Scenario: Code generation with Claude Code.* Claude wrote a payment module. You ask the same session to review it, and it finds no problems. A colleague finds two. What is the best process change?
- A. Enable extended thinking in the same session
- B. Use a separate Claude instance that does not have the reasoning from the first session
- C. Add "be very critical and find at least two problems" to the review prompt in the same session
- D. Ask the same session to review the code two times

**E30.** *Scenario: Code generation with Claude Code.* You want review comments only for real defects. Which instruction gives the best precision?
- A. "Report null dereferences, SQL injection and resource leaks. Skip naming and format."
- B. "Be conservative, use your best judgment, and do not report small or uncertain problems."
- C. "Report only problems that you are sure about."
- D. "Report the five most important problems."

### D1 Agentic Architecture & Orchestration

**E31.** *Scenario: Multi-agent research system.* A coordinator never starts its subagents. The agent definitions are correct. What should you check first? #core
- A. That the coordinator's `allowedTools` contains `"Task"`
- B. That the coordinator has a longer system prompt
- C. That all subagents share one session with the coordinator
- D. That each subagent has the `Task` tool

**E32.** *Scenario: Multi-agent research system.* The synthesis subagent writes a report without the findings of the search subagent. Why? #core
- A. The synthesis subagent needs web access
- B. The coordinator did not put the findings in the synthesis subagent's prompt
- C. The search subagent used too many tokens
- D. The subagents did not run in the same turn, so their shared memory was empty

**E33.** *Scenario: Multi-agent research system.* Four subagents research independent topics, but they run one after the other. How can you make them run in parallel?
- A. Each subagent starts the next subagent
- B. The coordinator uses `fork_session` four times
- C. The coordinator emits one `Task` call in each turn
- D. The coordinator emits four `Task` calls in one response

**E34.** *Scenario: Multi-agent research system.* A report about "renewable energy" covers only solar and wind. Each subagent did its task correctly. What is the most probable cause?
- A. The search tool returned too many results
- B. The subagents do not have enough context
- C. The coordinator divided the topic too narrowly
- D. The synthesis agent removed the other topics

**E35.** *Scenario: Multi-agent research system.* Simple questions take as long as difficult ones, because each query uses all five subagents. What should you change?
- A. Remove two subagents
- B. Set a time limit for each subagent
- C. Let the coordinator select the subagents that the query needs
- D. Use a faster model for all subagents

**E36.** *Scenario: Multi-agent research system.* Two subagents find the same articles, so half of the work is duplicate. Which change is best?
- A. Let the subagents talk directly to each other
- B. Run the subagents in sequence
- C. Delete the duplicate articles in the synthesis step, before the report is written
- D. Give each subagent a different subtopic or source type

**E37.** *Scenario: Multi-agent research system.* The first synthesis has gaps. What should the coordinator do?
- A. Tell the synthesis agent to fill the gaps from its own knowledge and to mark these parts as general information
- B. Send specific queries for the gaps to the subagents, then run the synthesis again
- C. Publish the report without a comment
- D. Start the full research again from the beginning

**E38.** *Scenario: Multi-agent research system.* Which coordinator instruction helps a search subagent adapt to unexpected results?
- A. "Search the web."
- B. "Find primary sources from 2024 or later that measure the effect on wages. Include opposing evidence."
- C. "Search for 'AI wages', open the first five links, copy the second paragraph of each page, and return the text in the same order."
- D. "Do the same search as the last time."

### D2 Tool Design & MCP Integration

**E39.** *Scenario: Multi-agent research system.* The synthesis agent has 16 tools and sometimes starts web searches. What is the best correction? #core
- A. Give it only the tools that it needs for synthesis
- B. Give all agents the same 16 tools
- C. Add "do not search the web in this role" to its system prompt
- D. Increase its context window

**E40.** *Scenario: Multi-agent research system.* A subagent uses the general tool `fetch_url` to open pages that are not documents. What does the guide recommend?
- A. Remove all network tools
- B. Add a list of all permitted URLs to the prompt
- C. Replace it with a tool such as `load_document` that validates document URLs
- D. Set `tool_choice` to `"any"`

**E41.** *Scenario: Multi-agent research system.* `analyze_content` and `analyze_document` have almost the same description. One is for web results, and one is for PDF files. Which change is best?
- A. Put `analyze_document` first in the tool list, because PDF files are more frequent than web results
- B. Merge the two descriptions into the system prompt
- C. Rename the first tool `extract_web_results` and give it a web-specific description
- D. Remove both descriptions

**E42.** *Scenario: Multi-agent research system.* Subagents make many calls only to find out which reports exist in an archive. Which MCP feature decreases these calls?
- A. A second MCP server with the same tools
- B. An MCP resource that shows the catalog of reports
- C. A longer timeout for the archive tool
- D. A prompt that says "make fewer calls"

### D5 Context Management & Reliability

**E43.** *Scenario: Multi-agent research system.* One of four sources is not available. The subagent returns an empty list and the status "success". Why is this wrong? #core
- A. The coordinator must stop the full workflow for each failure, and it did not get this instruction
- B. An empty list uses too many tokens
- C. The coordinator cannot see the failure, so the report has a hidden gap
- D. The subagent must never return a status

**E44.** *Scenario: Multi-agent research system.* Two reliable studies give 12% and 19% for the same measure. What should the document analysis agent return? #core
- A. The average, 15.5%
- B. The value from the newer study, with a note that the older study is not correct
- C. Both values, each with its source and date, and a note about the conflict
- D. The value that agrees with the other findings

**E45.** *Scenario: Multi-agent research system.* The final report has correct claims, but nobody can find their sources. Where should you correct this?
- A. Make each subagent return claim–source pairs, and keep them through the synthesis
- B. Ask the synthesis agent to add the most probable source to each claim after the report is complete
- C. Add a list of all visited URLs at the end
- D. Run the search again after the report is complete

### D4 Prompt Engineering & Structured Output

**E46.** *Scenario: Structured data extraction.* Some invoices have no purchase order number. The schema makes `po_number` required, and Claude invents numbers. What should you do? #core
- A. Retry until the number looks correct
- B. Remove `po_number` from the schema
- C. Make `po_number` nullable, so Claude can return null
- D. Add "do not invent numbers" to the prompt and keep the field required

**E47.** *Scenario: Structured data extraction.* You use `tool_use` with a strict JSON schema. Which error can still occur? #core
- A. A text value in an integer field
- B. A field name that is not in the schema
- C. A missing closing bracket
- D. The line items do not add up to the total

**E48.** *Scenario: Structured data extraction.* A pipeline has three extraction tools for three document types. The type is unknown. Claude sometimes answers with text. Which setting does the exam guide recommend?
- A. `tool_choice: "auto"`
- B. No tools, with JSON in the prompt
- C. `tool_choice: "any"`
- D. Forced selection of the first tool

**E49.** *Scenario: Structured data extraction.* The `category` enum has 8 values. New document types appear each month, and Claude puts them in incorrect categories. Which schema change is best?
- A. Add 50 more values to the enum
- B. Add the value `"other"` and a detail text field
- C. Change `category` to a free text field
- D. Make `category` a number

**E50.** *Scenario: Structured data extraction.* Validation fails because a date has the format "3 May" and not "2026-05-03". What should the retry request contain? #core
- A. Only the document and the same prompt, so that the error does not influence the model
- B. The document, the failed extraction and the exact validation error
- C. The failed extraction without the document
- D. Only the text "Try again"

**E51.** *Scenario: Structured data extraction.* The tax ID is in a separate contract that was not sent. Five retries fail. What should the pipeline do?
- A. Use a stricter schema
- B. Ask the model to estimate the tax ID
- C. Increase the number of retries to ten, and send a more detailed validation error to the model each time
- D. Stop the retries, mark the field as missing, and get the contract or send the item to a person

**E52.** *Scenario: Structured data extraction.* You want to find invoices where the printed total is wrong. Which extraction design helps most?
- A. Extract `stated_total` and `calculated_total`, and compare them
- B. Extract only the printed total
- C. Extract only the sum of the lines
- D. Ask the model if the invoice looks correct

**E53.** *Scenario: Structured data extraction.* The team processes 20,000 old contracts once. The results are necessary next week. Which method is best? #core
- A. The Message Batches API, with a `custom_id` for each contract
- B. One request that contains all contracts
- C. An agent that opens each contract with a tool in the batch request
- D. Synchronous calls in a loop

**E54.** *Scenario: Structured data extraction.* In a batch of 500 documents, 12 fail because they are too long. What should you do?
- A. Send the same 12 documents again without a change
- B. Send all 500 documents again in a new batch, so that all results come from the same run
- C. Find the 12 by `custom_id`, divide them into chunks, and send only these again
- D. Ignore the 12 documents

### D5 Context Management & Reliability

**E55.** *Scenario: Structured data extraction.* Extraction accuracy is 97% in total. The team wants to remove human review. What must they check first? #core
- A. The number of tokens for each document
- B. The accuracy for each document type and each field
- C. The accuracy on one more random document
- D. The average time for each document

**E56.** *Scenario: Structured data extraction.* Reviewers check only low-confidence results. How can the team find new types of errors in high-confidence results?
- A. Ask the model to check its own high-confidence results again and to report each error that it finds
- B. Take regular stratified random samples of the high-confidence results
- C. Wait for customer complaints
- D. Lower the confidence threshold to zero

**E57.** *Scenario: Structured data extraction.* The model returns a confidence value for each field. How should the team set the review threshold?
- A. Use 0.9 for all fields, because it is a high value
- B. Use the average confidence of the last batch
- C. Let the model set its own threshold
- D. Compare the confidence values with a labeled validation set

### D2 Tool Design & MCP Integration

**E58.** *Scenario: Structured data extraction.* The extraction tool cannot read a file because the service account has no access. Which error data helps the agent most?
- A. Category "permission", `isRetryable: false`, and a clear description
- B. The text "Operation failed"
- C. Category "transient", `isRetryable: true`
- D. An empty document

**E59.** *Scenario: Structured data extraction.* You must run `extract_metadata` before the enrichment tools. Which design does the exam guide describe?
- A. Remove the enrichment tools permanently
- B. Force `extract_metadata` in the first request, then do the next steps in later turns
- C. Put `extract_metadata` last in the tool list
- D. Set `tool_choice: "any"` and hope that Claude selects it

**E60.** *Scenario: Structured data extraction.* A general tool `process_document` extracts data, writes summaries and checks claims. Its results are not consistent. Which design is best?
- A. Divide it into three tools with clear inputs and outputs
- B. Call it three times and combine the results
- C. Increase the maximum length of its output
- D. Add a parameter named `mode` without a description

# ANSWER KEY & REASONING

**E1 – D.** `stop_reason` is the structured signal for loop control. Words in the text, a fixed iteration count and the presence of text are not reliable stop signals. *(Task 1.1)*

**E2 – B.** Claude sees only the messages that you send. The tool result must go into the history before the next request. *(Task 1.1)*

**E3 – D.** A rule that must always hold needs enforcement in code. Prompts and examples decrease the failure rate but do not make it zero. *(Task 1.4)*

**E4 – A.** A `PostToolUse` hook changes the tool result in code, so the model always gets one format. A prompt instruction gives only probable compliance. *(Task 1.5)*

**E5 – A.** The hook must act before the refund occurs. A report and an audit log act too late, and a description is only guidance. *(Task 1.5)*

**E6 – B.** The agent should divide the message into separate items, use the shared context, and then combine the results. Many problems in one message are not a reason to escalate. *(Task 1.4)*

**E7 – D.** The person has no transcript, so the handoff must contain all the facts that are necessary to act. *(Task 1.4)*

**E8 – C.** Stale tool results make a resumed session unreliable. A new session with a structured summary and fresh data is safer. *(Task 1.7)*

**E9 – D.** The description is the main signal for tool selection. It is also the smallest change. A classifier adds a component before you correct the cause. *(Task 2.1)*

**E10 – A.** The agent needs to know the type of failure. A timeout can be retried, but an incorrect ID or a policy violation cannot. *(Task 2.2)*

**E11 – A.** A successful query with no matches is a valid result. If the tool reports an error, the agent retries for no reason. *(Task 2.2)*

**E12 – C.** Forced selection names one tool. `"any"` forces some tool, but not a specific one. Note: documentation for current models says to use only `auto` or `none`. *(Task 2.3)*

**E13 – A.** An explicit request for a person is an escalation trigger. The agent must obey it immediately, without investigation. *(Task 5.2)*

**E14 – B.** More than one match needs clarification. A guess can show or change the wrong account. *(Task 5.2)*

**E15 – D.** Repeated summaries lose exact values. A separate facts block is not summarized, so the values stay correct. *(Task 5.1)*

**E16 – C.** User-level files are not in version control, so a new member does not get them. The other three locations are shared through the repository. *(Task 3.1)*

**E17 – D.** `/memory` shows the loaded files, so you find the cause before you change anything. *(Task 3.1)*

**E18 – B.** `.claude/rules/` is the modular alternative to one large file. Copies become different from each other over time. *(Task 3.1)*

**E19 – C.** `@import` includes only the files that a package needs and keeps one source for each standard. *(Task 3.1)*

**E20 – D.** A preference goes in `CLAUDE.md`. A prohibition goes in a permission rule. An action that must run each time goes in a hook. *(Task 3.1)*

**E21 – A.** `context: fork` runs the skill in an isolated subagent, so its output does not fill the main conversation. *(Task 3.2)*

**E22 – D.** `argument-hint` shows the developer which parameters the skill needs. *(Task 3.2)*

**E23 – C.** A personal skill with a different name does not affect other members. *(Task 3.2)*

**E24 – A.** A glob pattern applies to the file type in all directories and loads only for matching files. A rules file without `paths` loads always. *(Task 3.3)*

**E25 – D.** A change with many files and more than one approach needs a plan. Direct execution is for changes with a clear scope. *(Task 3.4)*

**E26 – B.** The scope is clear and small. Plan mode adds time and gives no benefit here. *(Task 3.4)*

**E27 – D.** Concrete examples communicate a transformation better than prose when prose gives different results. *(Task 3.5)*

**E28 – C.** Few-shot examples are the most effective method when instructions give inconsistent output. *(Task 4.2)*

**E29 – B.** The session that wrote the code keeps its reasoning and does not question it. An independent instance finds more subtle problems. *(Task 4.6)*

**E30 – A.** Explicit categories define what to report and what to skip. General words such as "sure" and "conservative" do not improve precision. *(Task 4.1)*

**E31 – A.** The `Task` tool starts subagents. The coordinator cannot use it if it is not in `allowedTools`. *(Task 1.3)*

**E32 – B.** A subagent has an isolated context. It gets only the information that is in its prompt. *(Task 1.3)*

**E33 – D.** Several `Task` calls in one response run in parallel. Calls in separate turns run in sequence. *(Task 1.3)*

**E34 – C.** If each subagent does its task correctly, the problem is in the division of the work. The coordinator must cover the full topic. *(Task 1.2)*

**E35 – C.** The coordinator should analyze the query and select subagents dynamically. The full pipeline is not necessary for each query. *(Task 1.2)*

**E36 – D.** Separate scopes prevent the duplicate work. If you delete duplicates later, you still pay for the searches. *(Task 1.2)*

**E37 – B.** The coordinator evaluates the result and delegates specific new work until the coverage is sufficient. Knowledge without a source breaks attribution. *(Task 1.2)*

**E38 – B.** Goals and quality criteria let the subagent adapt. A step-by-step procedure fails when the results are different from the expectation. *(Task 1.3)*

**E39 – A.** Agents misuse tools outside their role, and many tools make selection less reliable. Remove the tools that are not necessary. *(Task 2.3)*

**E40 – C.** A constrained tool makes the incorrect use impossible. A list in the prompt is only guidance. *(Task 2.3)*

**E41 – C.** A specific name and description remove the overlap that causes incorrect selection. *(Task 2.1)*

**E42 – B.** Resources give agents a view of the available content, so they do not need exploratory tool calls. *(Task 2.4)*

**E43 – C.** An error that looks like an empty success hides the problem. The opposite extreme, to stop the full workflow, is also an anti-pattern. *(Task 5.3)*

**E44 – C.** Keep both values and show the source of each. The date can also explain the difference. *(Task 5.6)*

**E45 – A.** Attribution is lost when findings are compressed. A structured link between claim and source must go through every step. *(Task 5.6)*

**E46 – C.** A required field makes the model produce a value. A nullable field permits the correct answer: the information is not there. *(Task 4.3)*

**E47 – D.** A strict schema removes syntax and structure errors. It cannot check the meaning of the values. *(Task 4.3)*

**E48 – C.** `"any"` makes Claude call one of the tools and lets it select the correct one. Note: documentation for current models says to use only `auto` or `none`. *(Task 4.3)*

**E49 – B.** `"other"` plus a detail field keeps the known categories clean and records the new types. *(Task 4.3)*

**E50 – B.** Specific error feedback lets the model correct itself. It needs the document and its earlier result. *(Task 4.4)*

**E51 – D.** A retry cannot find information that is not in the source. It helps only with format and structure errors. *(Task 4.4)*

**E52 – A.** Two separate values show the difference in code. One value alone hides the problem. *(Task 4.4)*

**E53 – A.** The work is not urgent, so the 50% lower cost is useful. `custom_id` connects each result to its contract. The batch API does not support multi-turn tool calls in one request. *(Task 4.5)*

**E54 – C.** Send again only the failed items, after you correct the cause. The same request fails again for the same reason. *(Task 4.5)*

**E55 – B.** A high total can hide a bad segment. Check each document type and field before you decrease the review. *(Task 5.5)*

**E56 – B.** Stratified random samples measure the error rate in results that nobody reviews and find new error patterns. *(Task 5.5)*

**E57 – D.** A confidence value has no meaning until you calibrate it with labeled data. The correct threshold can be different for each field. *(Task 5.5)*

**E58 – A.** An access problem does not disappear after a retry. The category and the flag prevent useless attempts. *(Task 2.2)*

**E59 – B.** Forced selection makes sure that the specific tool runs first. Note: documentation for current models says to use only `auto` or `none`. *(Task 2.3)*

**E60 – A.** Purpose-specific tools with clear contracts are easier to select and give consistent results. *(Task 2.1)*
