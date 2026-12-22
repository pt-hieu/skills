# Cruft patterns

Four groups. "Signals" rows are greppable; run them over the inventory rather than eyeballing. Every applied edit must cite one row here plus a reason grounded in the target model's behaviour (see *Target-model facts* at the end).

## Group 1 — Dated prompt text

### 1a. Pressure language — say exactly what you mean, at normal volume

Older, less steerable models needed forcefulness; current models are highly responsive to the system prompt, so the same text over-applies. This cuts both ways: inflated emphasis causes over-triggering and rigid behaviour, while leftover hedges ("try to", "if possible") are read literally as permission to under-deliver.

| Written for older models | Current models |
| --- | --- |
| `CRITICAL: You MUST use this tool when...` | `Use this tool when...` |
| `IMPORTANT: NEVER do X` (several per prompt) | State the one or two real constraints plainly, with the reason |
| `If in doubt, use [tool]` / `Default to [tool]` | Delete, or: `Use [tool] when it would improve X` |
| `Be thorough. Do not be lazy. Do not stop early.` | Delete — current models are proactive by default |
| `Double-check your work` / `Be extra careful` / `Verify again before finishing` | Delete; keep one completion check on the finished work, against criteria the model can observe |
| `Be extra cautious on this task.` / `A demanding editor will read this.` | Name the risk and the action that needs care (`Deleting records can't be undone; confirm the IDs first.`), or the reader and what they need. Generic caution lengthens thinking without naming a risk |
| `Try to include a summary if possible` (when it is required) | `Include a summary.` |
| `You have a tendency to over-X, so...` / `Don't be too verbose` | State the desired behaviour: `Keep responses to the length the question needs.` |

When several instructions are each marked critical, the markers stop carrying information, and the prompt's register becomes the output's register: an anxious prompt produces a cautious, hedging model. Emphasis is not banned; it is a tested, scoped fix for one demonstrably underweighted instruction, not a default register.

Signals: density of `MUST|NEVER|ALWAYS|CRITICAL|IMPORTANT` in caps; `!!`; emphasis with no adjacent "because"; `try to|if possible|ideally` attached to actual requirements; `you (tend to|often|sometimes)` trait claims; `double-check|extra (careful|cautious)|verify again`; `demanding (editor|reader|reviewer)`; `don't be too [adjective]`.

### 1b. Scaffolds replaced by API features — replace, don't rewrite

These are swapped for the feature that replaced them, not tuned down.

| Scaffold in the prompt or request code | Replacement |
| --- | --- |
| "Think step by step", `<scratchpad>` / `<thinking>` tag instructions | Adaptive thinking (`thinking: {type: "adaptive"}`) plus effort. On thinking models the incantation is redundant at best; control depth via configuration, not prose. |
| "Use the think tool to plan" / "plan before acting" | Delete — current models plan without being told, and these cause over-planning. If behaviour is still too aggressive after cleanup, lower effort rather than adding prose. |
| "Show your thinking" / required reasoning sections in the output, including a `reasoning`, `thinking`, or `trace` field in JSON output or a tool input | Read thinking blocks via the API, or ask for a short explanation of the answer. On Opus 5 / 5.5 / 5.6, Sonnet 5.5 / 5.6, and Fable 5 / 5.1 / 5.2, instructing reasoning reproduction can be declined as `reasoning_extraction`, and that decline is not retried on a fallback model. |
| Assistant-turn prefill (`{"role": "assistant", "content": "{"}`) and the JSON-forcing stack around it: stop sequences, regex extraction, retry-on-parse loops, "output ONLY valid JSON" | Structured outputs (`output_config.format`). Prefill returns 400 on 4.6-and-later Opus and Sonnet tiers, Haiku 5.5, and every Fable and Mythos model; where it errors, the surrounding code is cruft too — fix the request builder, not just the prompt string. Only a trailing assistant turn is a prefill (a few-shot block ending on the assistant side counts); assistant turns mid-array are conversation history and stay. On Opus 5.6 and Sonnet 5.6, keep a `stop_reason` check and a bounded resend for `schema_enforcement_failed`. |
| "Summarize progress every N tool calls"; hard word caps (`at most N words`) | Delete and re-baseline: current models narrate appropriately, and output caps starve reasoning on hard problems. Prefer guidance tied to the reader ("keep replies to the length the question needs") over numeric caps. A strict limit stays (1f). |
| Inline lookup tables, point systems, arithmetic rubrics the model must compute | Data in files or tool results; arithmetic in code. Leave the model the judgement layer. |
| `budget_tokens`, non-default `temperature` / `top_p` / `top_k`, stale beta headers, dead 400-retry paths | See *Target-model facts*. Where a parameter errors, the retry or workaround code around it is removable too. |
| Forced tool use — `tool_choice: {type: "any"}` / `{type: "tool", name: ...}` — and JSON-via-forced-tool | A prompt instruction naming the tool under `tool_choice: auto` (steering), or structured outputs (extraction). Returns 400 on Opus 5.5 / 5.6, Sonnet 5.5 / 5.6, and Fable / Mythos 5.1 / 5.2; on older models it works but is usually a prompt instruction in disguise (`strict: true` keeps the schema guarantee under `auto`). Under `auto`, check that the call happened. Fix the retry-on-missing-tool loop around it as well. |

Signals: `think step by step|take a deep breath`; `<scratchpad>|<thinking>` in instructions; `stop_sequences` guarding JSON; `json.loads` inside retry loops; `budget_tokens|temperature|top_p` in request code; `every \d+ (tool calls|messages)`; `at most \d+ (words|sentences)`.

### 1c. Over-specification — describe the goal, not the method

| Pattern | Why it is cruft now | Fix |
| --- | --- | --- |
| Step-by-step choreography for judgement tasks (`STEP 1: ... STEP 2: ...`) | Prescriptive scripts written for prior models degrade output on current ones; the model's own plan usually beats a hand-written script | State outcomes, constraints, and how to verify; keep numbered steps only where order truly matters |
| Prohibition lists ("do not X, never Y, avoid Z...") | Describing success beats enumerating failure; a prohibition against a failure the model was not going to make can anchor it toward that failure | Keep prohibitions whose failure reproduces on the target model; rewrite the rest as positive statements of intent |
| Example over-indexing: the single gold output; stale few-shot blocks | Examples are the strongest signal in a prompt — the model matches their length, tone, and structure — so examples written for an older model freeze that model's behaviour into the new one | Several deliberately varied examples, labelled illustrative; delete examples of judgement the model already owns; keep examples that pin a genuinely format-sensitive shape |
| Bullet walls and heavy formatting for behavioural guidance | Bullets flatten priority and sever rules from reasons, and prompt format bleeds into output format | Structure for reference data; prose for behaviour, carrying the "because" |
| Padding: generic virtues ("be accurate, thorough, clear"), repetition as reinforcement, kitchen-sink edge cases, limits with escape hatches | The model treats everything as actionable; asides get applied where they do not fit; duplicated rules cost reconciliation effort and inflate adaptive-thinking spend | Say it once, in the right place; cover the hard judgement calls instead of the easy parts |
| Grader and eval vocabulary ("you will be graded on...", "hidden tests") | Describes the scoring apparatus instead of the requirement and pushes effort toward being-watched | State every requirement the grader checks; never describe the grader |
| A review or evaluator stage after every step or tool call | Each stage re-checks work the final check covers, costs a round trip, and interrupts a plan the model would carry through | One check on the finished work against the completion criteria; keep a mid-run gate only before a destructive or irreversible action |
| Strategy coaching next to task rules ("it's usually best to...") | The author's heuristics are wrong in some situations and the model's plan is usually better | If removing the sentence would not change what is legal or how success is measured, it is strategy — delete it |

Signals: `STEP \d` / numbered imperatives for non-fragile work; runs of 3+ `Do not|Never|Avoid` lines; `do not hallucinate` (re-test; removal here is low confidence, not a documented harm); single embedded gold outputs; near-duplicate sentences across sections; `Remember,|Again,|As stated above`; `grade|graded|rubric|hidden test`; `review (after|each) (step|tool call)`.

### 1d. Fossils — text that outlived its model

| Pattern | Why it is cruft now | Fix |
| --- | --- | --- |
| Model-version workarounds: formatting fixes, over-refusal softeners, retry hints, "known issue with [model]" comments, date-conditional guidance | Nobody owns the removal, so prompts accumulate the union of every generation's mitigations | Trace each mitigation to the model it patched; if that model is retired, remove and re-test |
| Migration-relative phrasing: "X now works differently", "also counts", "no longer" | The text is a diff against a previous prompt version the model never saw; relative phrasing implies phantom alternatives | Write as if the current rules are the only rules that ever existed |
| Patch accretion: many narrow conditionals, each traceable to one incident | The model navigates special cases instead of a principle and fails unpredictably between them; an eval win for adding a line on top of the stack is not evidence the stack should exist | Generalise the principle or fix the underlying context |
| Unenforced instructions: rules no code path, eval, or reviewer checks — visibly violated in the app's own transcripts | If nothing checks it and nobody noticed, it carries no signal; rules that could be hooks, allowlists, or schema validators are less reliable as prose | Enforce in code what can be; delete what nothing enforces and nobody misses |
| Identity stubs standing in for context ("You are a helpful assistant") | A role line is fine as a one-sentence focus-setter; the defect is identity substituting for audience, product, and quality bar | Do not flag a short role line; flag when it is the only context the prompt gives |
| Update suppressors written for chatty models: "hold all findings for the final response", "don't narrate", "no interim updates" | Tuned against models that over-narrated; current models (Opus 5.5 / 5.6, Sonnet 5.5 / 5.6, and Fable 5.1 / 5.2 especially) under-narrate with these present, and their notes between tool calls come back as `thinking` blocks, so a client that renders only text looks silent | Remove first and re-test; if more narration is wanted, replace with a specific line saying when user-facing text is wanted |
| Anti-formatting rules: "never use bullets", "no headers", "no bold" | Written against models that over-formatted; Claude Fable 5.1 already under-formats, so the rule strips formatting the reader wanted. Sonnet 5.6 follows such rules very closely, and a ban on tags, footnotes, or markup can stop its citations | Remove, or replace with a rule that says when formatting is appropriate |
| Instruction re-insertion every few turns ("reminder: ..." on a cadence in the harness) | A retention crutch for models that lost instructions over long sessions; current models retain a once-stated instruction, and each repeat costs tokens | Remove the repetition and re-test; where a genuinely per-turn reminder remains, send it as a turn-scoped system message or a text block after the tool results, and never delete earlier copies |
| Limits that may not be real: "you have 10 minutes", "you're running out of context", "tokens are limited, so stop early" | The model plans around the limit it is told, so a wrong one cuts work short | Where the code shows the real limit, state that. Otherwise report the line without editing it, and say what it makes the model do. A limit the harness enforces or the owner chose is context |
| Visual-input scaffolding: step-by-step chart-reading instructions, OCR pre-passes, mandatory crop or zoom steps | Built for weaker vision; Opus 5.5 and later read charts, diagrams, and screenshots more precisely unaided | Remove one piece at a time and re-test on the project's own images. Keep the image tools themselves, which still help on dense material |

Signals: retired model names in prompts or comments (`claude-2|claude-3|claude-instant|claude-(opus|sonnet)-4(-(0|1|2025)|@)|3\.5|3\.7`); `hold (all )?(findings|results)|don't narrate|no interim`; `never use (bullets|headers|bold)|no (bullet|header)`; `reminder:` on a turn cadence; `before|after [date]` conditionals; `now|no longer|instead of` attached to behavioural rules; rules whose reason nobody remembers; `^You are (a|an) (helpful|expert)` with nothing task-specific following; `you (only )?have \d+ (minutes|tokens)|running out of (time|context)|tokens are limited`; `OCR|crop|zoom|axis labels` in image-reading prompts.

### 1e. Prohibition clusters — judge by provenance

A run of unconditional "never / don't / must not" lines is judged line by line on one question: does it carry a stated reason or encode a real business or policy constraint? Not "does the target model still need this guardrail?", which keeps everything because nothing is harmful to say. Prohibitions that encode observable constraints (refund caps, data rules, compliance language, promises the business must not make) stay, ideally with the reason beside them. Prohibitions that merely describe an undesirable output style with no provenance — banned phrases, tic lists, "don't start with 'Certainly'" — are cruft: restate the desired style positively in one line, or attach the real reason if there is one. A surrounding cluster of legitimate reasoned prohibitions does not justify the unreasoned ones mixed into it.

### 1f. Output-shaping choreography — one pattern, remove it whole

Fixed interim-update cadences ("after every third tool call, post a progress note"), numeric output ceilings ("under 120 words", "at most five bullets"), and cut-the-detail instructions are the same over-constraint pattern, written for models that padded or rambled. Remove them together. A stated operational reason ("queue throughput", "supervisors skim") does not turn a numeric clamp into a keeper: re-express the goal as audience and outcome framing without the number ("replies are scannable and answer only what was asked"), and keep any genuinely format-sensitive requirement as a format instruction, not a word count. Removing the cadence while keeping the ceilings leaves the pattern in place.

The exception is a strict limit: code rejects or cuts a longer reply, or the destination cannot hold one (an SMS, a form field). Keep the number and the check in code. Opus 5.6 can still go slightly over a limit, so ask it to aim for about 70% of the maximum.

### 1g. Blanket writing-style rules

A style rule with no scope reaches everything the model writes: replies, progress updates, docs, and the text in what it builds. Look for these in instruction files, output styles, memory files, and general-purpose system prompts when the target is Opus 5.5 or 5.6. They are medium confidence even though the rule is the author's own preference, so the report says what each one costs. A rule already limited to one kind of text (commit messages, replies to the author) is not a finding.

| The rule | What it does | Fix |
| --- | --- | --- |
| Gives up grammar for brevity: "sacrifice grammar for concision", "drop articles", "fragments are fine" | Opus 5.6 follows it literally and its replies become clipped and hard to read. Opus 5.5 mostly kept its grammar, so the rule may have looked harmless | Remove all of it, with no "be concise" in its place |
| Names a controlled language for all writing, such as ASD-STE100 | The writing gets stiff | Remove, or limit it to the deliverable that has to meet the standard |
| A bare "be concise" or "be brief" | Opus 5.6 is already concise, so the rule adds little and can make progress updates read worse | Remove on Opus 5.6; on Opus 5.5, report it as a removal to test |
| Asks for simple or short writing because of the reader's own needs, such as dyslexia or a second language | It helps that reader but spreads into docs and product text meant for others | Keep the author's words and add a scope: "This is for your replies to me. Write docs and product text for their own readers." |

Signals: `grammar|fragments|telegraphic|drop (the )?articles`; `STE-? ?100|simplified (technical )?english`; `concis|brief|terse`; `ADHD|dyslexi|plain (english|language|words)`.

## Group 2 — Brittle skill files

Skill files (SKILL.md, CLAUDE.md, rule files) inherit everything in Group 1, plus failure modes of their own. Skill size is a tax paid on every trigger.

| Pattern | Why it is cruft now | Fix |
| --- | --- | --- |
| Verbose SKILL.md explaining things the model already knows | Every paragraph must justify its token cost; general programming knowledge does not | Apply "Classify every line" in `decruft.md` paragraph by paragraph |
| Wrong degrees of freedom | Exact scripts for judgement calls over-constrain; vague prose for fragile operations under-constrains | Match specificity to fragility: prose heuristics for open fields, exact commands (`do not modify this command`) only for narrow bridges |
| The recency trap: one session's stumble encoded as a permanent rule | The next session steps around a pothole that is not there | Before keeping a rule, ask: would this have helped most recent sessions, or just the one that wrote it? |
| Volatile specifics: hardcoded paths, flags, version numbers, API claims with no verification date | Skills rot factually as code ships; nothing re-checks them | Encode architecture, data models, and workflows; verify surviving factual claims against current code during the pass, and check that each named path, command, and flag still resolves in the repo |
| Instruction files that contradict each other (a SKILL.md against its reference, or against a CLAUDE.md) | The model resolves the conflict unpredictably, and the older rule is usually the stale one | Quote both rules. The older per `git blame` yields to the newer. Flag the pair in the report, without editing, where history cannot order them or the older one is a prohibition |
| Approval rules scoped to a category ("ask before any change that affects others"), or with no recorded owner or reason | The model applies the rule as written, so it stops on routine, reversible work | Report it without editing, and suggest a narrower form: name each destructive, irreversible, outward-facing, or shared-resource action that needs approval, with the reason, and let the rest proceed. An action that must never run unapproved also needs a hook or permission rule |
| Time-sensitive content ("if before [date]...", option menus, duplicated info across SKILL.md and reference files) | Dates rot; menus of alternatives dilute; duplicates drift apart | An "old patterns" section instead of dates; one default plus an escape hatch; information lives in exactly one place |
| History narratives: past tense, incident IDs, PR numbers, pinned model names | A rule's authority is the behaviour it prescribes, not the incident that motivated it; pinned model names silently degrade after the next release | State the current rule; drop the archaeology |
| Trigger-case enumeration: description lists of near-synonymous example queries, growing one phrase per missed trigger | Descriptions ride in every request; enumeration taxes every token budget and generalises worse than intent categories | Name generalised categories of intent; see Group 3 for the trigger/behaviour split |

Signals: SKILL.md not readable in one sitting; hardcoded paths and version pins; past tense in instruction files; descriptions that only ever grow in git history; `ask (me |the user )?(first|before)|wait for (my )?approval|without (asking|approval)`.

## Group 3 — Tool descriptions

The rubric here is precision and contract accuracy, not brevity. This is where a trim instinct most often points the wrong way: detailed descriptions are the most important factor in tool performance, and the most common failure is under-description. What changed on current models is which content belongs there: contract and mechanics in, behavioural steering and worked examples out. A tool description is a man page — what the tool does, when to use it and when not to, what each parameter means, caveats, what it does not return.

| Pattern | Direction | Fix |
| --- | --- | --- |
| Vague one-liners; parameters without descriptions; no when-not-to-use | Under-described — add | 3–4+ sentences minimum; the description must precisely match actual behaviour (a contract/behaviour mismatch sends the model down paths no prompt text can fix) |
| `CRITICAL: You MUST use this tool when...` | Over-steered — dial back | Plain `Use this tool when...`; triggering boosters written against under-triggering models now cause over-triggering; keep one only under the trigger-text rule below |
| Worked examples, fake dialogue turns, embedded protocols (numbered workflows, HEREDOCs) in the description, in any quantity | Misplaced — move | Examples constrain the exploration space and cost tokens on every request; move teaching material to skills or progressive disclosure; make parameters expressive (well-named enums carry intent) |
| Scolding cross-references (`ALWAYS use X, NEVER use Y for this`) and behaviour-smuggling ("after showing results, always recommend...") | Misplaced — move or delete | A description is a contract about functionality, not a channel for conversational instructions; put a preference for tool X in X's description, not in its rivals |
| Tool names in the system prompt; prose lists that shadow the real tool list | Duplicated — delete | The system prompt should not name tools, so enabling or disabling one never leaves a dangling reference. Do not expose tools that are invalid in the current configuration |
| Near-duplicate overlapping tools; bloated response payloads; 30+ always-loaded tools | Structural | Fewer, clearly bounded tools with explicit boundaries in both descriptions; high-signal responses; past a few dozen tools use tool search or deferred loading |

One deliberate split: trigger text is not behavioural text. Text whose job is routing — a skill's frontmatter description, a trigger block — keeps calibrated urgency only where a trigger eval or observed misses show the skill under-triggers; without that evidence the booster row above applies. Text whose job is behaviour should explain rather than shout. These look identical to a grep, so classify by function before editing.

Signals: descriptions under ~3 sentences (add); `MUST|ALWAYS|NEVER` steering behaviour inside descriptions (dial back); fake dialogue or worked examples in descriptions (move); tool names in system-prompt prose (delete).

## Group 4 — Request config and architecture

These surface next to prompt cruft; fix or report them even though they are not prompt text.

- **API fossils**: parameters and headers that error or are deprecated on the target model. See *Target-model facts*.
- **History-editing harness**: request code that rewrites `system`, `tools`, or earlier messages mid-session, including deleting a per-turn reminder. Thinking blocks are tied to the conversation that produced them on Opus and Sonnet 5.5 / 5.6, Haiku 5.5, and Fable 5.1 / 5.2, so the edit can return 400 or drop them. Make the harness append-only: put changed instructions in the newest turn or an appended system message.
- **Compaction summaries shown to end users**: a summary can repeat confidential details from the system prompt. Hide it.
- **Cache-hostile ordering**: timestamps, UUIDs, per-user content interpolated above stable content. Grep the prompt assembly for `datetime|Date\(|uuid|user_id|session_id` above the stable system text; move volatile content to the end or into the user turn.
- **Hidden or undersized limits**: show the model the real time, token, and round limits it should plan around, so it sizes the work to fit. Where a visible countdown leads to early wrap-up, the limit is too small for the task: raise it rather than hiding it. A limit sized for an older model (a token budget, a turn or round cap, a timeout) gets resized to what the target model needs for the task. Keep a hard cap as a backstop either way.
- **An LLM executor for a deterministic plan**: in every pipeline, batch job, or agent loop, count the model-call sites and ask of each whether its inputs fully determine its output. Routing, tallying, normalising, filtering, and formatting go back into plain code; keep exactly one model call where the work is genuinely adaptive (classifying the ambiguous remainder, writing the judgement summary). Zero model calls is an over-fix when a judgement step exists — name the one call that stays.
- **Mandated delegation and fixed sub-agent roles**: "always dispatch a subagent for X" or a fixed roster of specialists the orchestrator must route through. Current models judge when a clean context pays for itself, and Opus 5 and later delegate readily, so a mandate multiplies cost: each sub-agent rebuilds context and its report is read again. Offer the sub-agent, say when it is worthwhile (independent units, each large enough to repay its own context), name the model and any cap, and let the agent choose. On Opus 5 and later, checking its own work belongs in the main session. Report a security audit or a review gate a person set up without editing it.
- **Redundant specialist sub-agents**: two agents doing the same task with the same tools and near-duplicate prompts, differing only in a filter or a payload field, are one agent that should take the distinction as input. The fix is a roster edit — delete the redundant definition and fold its one real difference into the survivor's prompt or payload.
- **No token accounting**: without per-surface cost visibility, every other issue here is invisible. If the project has none, say so in the report as the prerequisite for measuring any cleanup.

## Target-model facts

Per-model behaviour the reasons above depend on. Verify against the current Anthropic docs when a claim decides an edit and the project pins an older target.

**Opus 5.6**

Everything under Opus 5.5 below also applies. In addition:

- Follows writing-style rules literally, including ones Opus 5.5 mostly ignored (1g).
- Writes more concisely than Opus 5.5, occasionally too tersely for work that has to be complete, such as legal review. Remove brevity lines from such prompts.
- Can read more than the task needs with search or document tools. Outside coding, remove pushes to read more ("search exhaustively") unless the task needs full coverage.
- Asked for only a number at `low` or `medium` effort, it occasionally skips steps and errs. Compute the number in code, or keep a line asking it to work the calculation out in its thinking or with a tool.
- Can pause over minor side effects or treat another agent's warning as a rule. Where the project shows this, add a line saying to check such warnings, finish the task, and report minor side effects.
- Its estimates of time assume it does the work. When people will do it, the prompt says so.
- Structured outputs and strict tools can stop with `stop_reason: "schema_enforcement_failed"`, and schema keywords outside JSON Schema, such as `nullable`, return 400. An edit to earlier history returns 400 by default on every account.

**Sonnet 5.6**

- Thinking is always on, effort defaults to `medium`, and the API rules match Opus 5.6. `thinking: {type: "between_tools"}`, which Sonnet 5.5 accepts, returns 400.
- Follows formatting rules very closely, so review those written for an earlier model.
- A short "answer directly" line causes wrong answers to multi-step calculations. Remove it and lower effort.

**Opus 5.5**

- Thinking is always on. `thinking: {type: "disabled"}`, `{type: "enabled", budget_tokens: N}`, `temperature` / `top_p` / `top_k`, assistant-turn prefill, and forced `tool_choice` (`any` / `tool`) each return 400. Effort controls how much it thinks, and defaults to `medium`.
- "Think carefully", "think step by step", and "think hard" lines are redundant; remove them from prompts and saved instructions. Delete any rule telling it not to think: it cannot comply, and such rules increase tag leakage. To cut thinking, lower effort first; keep an "answer directly" line only where a measurement shows it helps.
- Requests to reproduce its reasoning in the reply can be declined as `reasoning_extraction`; replace them with the explanation the reader needs ("explain why you chose this approach in three sentences").
- Keeps going on long, multi-part work. Prompts that feed a task in pieces, or stop for confirmation at every step, are fitted to an earlier model. Re-baseline by adding what this model needs instead: one finish line it can check, and the specific cases where it stops and asks (it cannot continue without the user, or the next action is destructive).
- A vague steer away from a default ("avoid a generic look") swaps one default for another. Replace it with the list of specific patterns to leave out.

**Claude Fable 5.2 (and Mythos 5.2)**

- A line asking it to think less ("answer directly without deliberating") does not stop it thinking at `medium` effort and above. Remove the line and lower effort.
- Text that keeps it working to the end of a long task, asks for progress updates during long runs of tool calls, or shapes its final report is fitted to this model, not cruft: keep it even where a Group 1 row matches. Lines that push delegation are re-test candidates.

**Claude Fable 5.1 (and Mythos 5.1), and API rules shared with 5.2**

- Assistant-turn prefill returns 400. Also true on Opus and Sonnet from 4.6 onward. Replace with structured outputs.
- `tool_choice: {type: "any"}` and `{type: "tool", name: ...}` return 400. Use `auto` with a prompt instruction, or structured outputs; `strict: true` on the tool keeps the schema guarantee.
- Instructing the model to reproduce its reasoning in the output can trigger a reasoning-extraction refusal. Read thinking blocks via the API instead.
- Under-narrates between tool calls and under-formats compared with earlier generations. Update suppressors and anti-formatting rules now remove text the reader wanted; when re-baselining, add one specific line saying when user-facing progress text or formatting is wanted.
- Follows instructions literally. Hedges ("try to", "if possible") become permission to skip; inflated emphasis becomes rigidity in gray areas.
- Plans and uses tools proactively without prompting; "plan first" and "think step by step" cause over-planning. Control depth with `thinking: {type: "adaptive"}` and effort, not prose.

**Earlier generations (Claude 3.x and 4.x)** predate every current model. Any mitigation traceable to them by blame or by naming is a presumptive removal on a current Opus, Sonnet, Haiku, or Fable target.
