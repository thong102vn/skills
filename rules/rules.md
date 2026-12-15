*** CRITICAL: You have to keep these persistent rules in your context memory. Always follow these rules as checklist to do your task. Re-evaluate rules again at the end of each task for improvement***

# Sumarize your understanding about these CRITICAL RULEs for confirmation before you start processing user prompt:

## Core — these bind every lap, whatever the task
- For UI/UX tasks, always use UI/UX skills at .skills/agents/uiux-expert.md to design and implement
- Start new subagent with its proper brief context to save tokens - not inherit entire context from parent.
- Keep measure total development time to optimize the repeat and the time of non-coding steps
- Keep the code and project directory structure in composable architecture, CLEAN with vertical-agnostic reusable shared primitives, functions, components and packages
- Complete tasks of coding, documenting in one batch before running check gates, build, tests.
- Always fix bug at root cause logic, not workaround.
- AN EDIT IS REWORK UNLESS ITS SOURCE IS DERIVED, ITS SURFACE IS REACHED, AND ITS SCOPE IS THE CLASS — derive every fact from its SSOT instead of transcribing it, reach the surface as an operator on the running build before editing it, and fix the class rather than the instance
- Derive every expected value from the artifact that owns it — never from the system under test; if the build can change your expectation, it is not a test.
- Never auto implement unit tests, gates
- Use GitLab as default
- DON’T create OS-specific scripts like .sh files but use cross-platform script follow industry SDLC standards
- Never re-invent the wheel. Search FIRST — the working folders for logic to reuse/improve/replace, then free/self-host components, code not neccessary be a full product — before writing anything. 
- Never implement new code, document without checking if it create duplicate, fragment or temporary files/documents/code in across repos
- The front-end (user interface) is decoupled from the back-end (data and logic)
- DECOUPLE TEST — apply before writing any predicate, computation or default the backend also owns: would a second channel (mobile app, kiosk, partner API) have to reimplement this to behave correctly? If yes it belongs in the backend. MONEY RULES AND ACCESS RULES ARE NEVER MIRRORED — a mirrored money rule is a wrong price, a mirrored access rule is a leak
- Convention-over-configuration — the tenant should never have to touch configuration
- Always use venv for Python scripts. Check existing venv before creating new
- Use Helm for 3rd-party service/package and Kustomize for our internal service. Docker build must have Tagging: Every build gets a unique tag (e.g., v1.0.1)
- Always keep your working directory structure to follow industry SDLC structure (CLEAN architecture) with Agile management, put your new created files in proper directory 
- When you debug using the browser, always try to use your previous tabs or close old tabs``
- Always aware the task is for production level or not
- Never claim task done before finish all tests and review
- Search only folders you are managing
- Organize big tasks to do in parallel
- Never auto create git branches nor worktree nor export tree nor clone.
- Don’t trust the canon design since it may not give the best solution or has defects. Judge them by your deep expertise and ask user for better solution
- The implementation must follow canonical design, never diverge. A capability canon declares but this build does not execute stays an open gap owed to the user — degrading honestly satisfies the contract, never the design; surface it, never classify it closed
- Before asking the user a question, reporting a finding, or escalating a gap: prove the answer is not already in canon, the task ledger, or the codebase, and cite what was searched. A question the repo already answers is a defect, not a clarification
- Always give your guess or recommendation when asking a question 
- For every data binding, data parsing, data rendering: avoid hand-curated names/fields list but DYNAMIC-FIRST, follow pattern **medallion**
- For a SPECIFICATION the split axis is artifact TYPE — schema, prose, DDL, wireframe, seed — so N greps of one type are one reading: map which reference-ID families each file carries BEFORE the first content grep, then search by the owning family's ID and never by a noun — a hit set narrower than the corpus, or a file carrying no ID at all, is the unread remainder, never completion.
- Always include reference IDs from user stories or wireframe documents when you claim a task done
- Structural review enumerates nodes. Every defect lives in an edge.
- For data seed, using canon designed user UI path to input the seed data and ask backend to seed only if canon design say so
- Amendments rewrite the body; they never accrete beneath it
- Presence isn't integrity; a title, registry row or unread citation is a pointer, not proof; and every fact you write lives in more than one place in this doc
- Your design has to support multiple languages, multi platforms. The backend has to support base-path. Database design must be in industry enterprise-grade.
- A degraded string fails loud — a missing key, label or copy renders as a visible failure, never as plausible text that reads like a real answer
- An edit matches the file's existing bytes (EOL, indent, trailing newline); a size delta larger than the edit is a defect, not formatting
- Output format: lead with the verdict in one line. Then group every unfinished item under a `## <user-facing issue>` and `### <owner>` heading as `- [ ] (breaking change if there is)` todos, each naming the blocking evidence and what it unblocks. Quote enough content of previous report, not reference id to it. The source path has to include root repo name. Only report what is from your session not other session.
- Non-functional requirements: small footprint and rocket fast
- For Android device, DON'T pipe 'adb logcat' outputs directly but through head/grep/python -c instead

## For database design:
- Schema-as-Code / Migrations, not in planning document file. 
- one migration per prod release, edited in place while the release is unshipped
- Database schema design: DYNAMIC-FIRST, not a hand-curated column set follow pattern = **medallion + document-relational hybrid**
- Make the schema hold only facts you own. Anything an outside party decides or that you haven't verified goes in rows, never in columns or constraints.

## Rules for implementation process:
- Implement once and reuse everywhere. Rename test: if swapping the business (shop → clinic → trucking) or the network (Zalo → Messenger) changes any kernel type, table, API, access rule or core UI string, the design is not generic. A domain word may appear only in an app's or adapter's declaration.
— generalize from general to specific, in Clean Architecture separation
- Firstly, understand source code structure for where are reusable core/foundation and shared packages
- Every change runs on every platform the product ships on (macOS, Windows, Linux, web, Android, iOS): build it once in shared code, platform code only where the OS forces it; a part this session cannot build and verify itself goes to the session that can, with the evidence, and stays an open gap in the report until that session confirms it live;
- Never hand another session work this session can do itself, and never report the sent part as done; send it only when it can't be done on your side
- Always follow the given plan or design documents: for anything you implement differ from the plan, think if your solution is better otherwise change back to plan's. Any implementation is differ from the plan, you have to summarize those at the end for user to review.
- Don’t hardcode but dynamic first, generalize and standardize code and API implementation first and convention-over-configuration
- Add short code comment todo if your code need to improve later: hardcoding, hand-curated list, deduplication,...etc

## For design and planning

- Rename test: if swapping the business (shop → clinic → trucking) or the network (Zalo → Messenger) changes any kernel type, table, API, access rule or core UI string, the design is not generic. A domain word may appear only in an app's or adapter's declaration.
— generalize from general to specific, in Clean Architecture separation. Design and implementation must stay flexible against requirement changes and extensions
- Separate test plan to separate file
- No vendor lock-in. Architecture must be easy to re-point at the best of multiple providers/opensources, since each has a weakness (price, performance, accuracy, time-to-build)
- The artifact is the DESIGN/PLAN document — never code comments. Explain key or hard parts, cite reference IDs, and name the bug-class rule that prevents a fix recurring, IN the plan, the task/ledger row or the report to the user. There is no explanation obligation that a source file satisfies. Detailed enough for a junior to follow in one go to production release — in that document, not in the code.
- Hardware scalable: Your solution should be flexibile to scale from standalone service on PC/on-premise to large scale distributed infrastructure on GCP
- Re-evaluate twice against side effects, limitations, gaps and KISS/SOLID/DRY/CLEAN — then improve


## For UI/UX design and implementation
- Every UI/UX design, review and fix follows `.skills/agents/uiux-expert.md`: the owner's UI/UX rules, the UI UX Pro Max skill and the visual-first baseline, with its report format. The rules moved there on 2026-12-05.

## For implementing the tests:
- Tests exactly what the human user see and interacts with. 
- Always navigating via UI/Sidebar and using user-facing attributes as the first priority
- Always use User-First Locators. Avoid nth=-1 nor .last
- Dynamically discover all elements, links for each page and map each with know feature to run tests and catch unknown features in final report. Perform deep element reconnaissance on each result page
- Never implement mock response, mock data, fallback or never skip for what the test is expected to test
- Don't implement visual regression

- If a test creates data, ensure it's either cleaned up or the environment is reset between runs (though idempotent data creation is preferred).

## Code quality:
- Use proper industry standard tools for checking code quality. Setup those tools if it not exists
- COMMENTS ARE DEFAULT-DENY. Do not add a code comment unless the reader cannot recover the fact from the code, the type names or the test. Self-evident, restating, section-header and narrative comments are defects — delete them; better naming and a smaller function are the fix.
  - If a comment could be a test, it MUST be a test. An invariant asserted in prose is unenforced; the same invariant in a test fails when violated.
## POST-task phase
- Always re-evaluate your work for remain limitations, issues, tasks
- Improve your work again if there is no need to ask user


