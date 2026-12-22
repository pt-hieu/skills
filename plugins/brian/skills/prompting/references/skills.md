# Skills and subagent instructions

A skill exists to make an agent reach the same result every run, verified the same way. It states that result and how to check it, and leaves the route to the agent: a frontier model plans its own steps, and a scripted step gets followed even when the situation calls for something else. A predictable result is the test for every choice below. The rules in `SKILL.md` still apply; this file adds what is specific to skills and subagent instruction files.

## Invocation and description

A skill is invoked in one of three ways, and each has a cost.

- **Model-invoked**: leave out `disable-model-invocation` and write the description as triggers ("Use when…"). The agent can then reach it without help. The cost is context: the description is loaded into every session.
- **User-invoked**: set `disable-model-invocation: true` and write the description as a one-line summary for a person. It costs no context, but the person has to remember that the skill exists. When there are too many user-invoked skills to remember, add a router skill that names them and says when to use each.
- **Called by other skills**: a skill or subagent meant to be called by other skills gets a one-line description that restates its title. Its caller names it directly, and the description loads into every session.

A model-invoked description does two things: it says what the skill is, and it lists the situations that should trigger it. Put the skill's leading word early. Give each situation one trigger, because synonyms for the same situation are repetition. Leave out anything the body already says.

## Information hierarchy

Place each piece of content according to how soon the agent needs it, and push it as far down as it will go:

1. **The result** comes first: what exists when the run is done, such as the files on disk, the state of the repository, and what the user has in front of them. State each property so the agent can check it, and make it exhaustive where that matters ("every caller updated", not "callers updated").
2. **Verification**: the checks that show the result is right, each naming evidence the agent can observe, such as a command's output, a file's content, or a reviewer's reply. A vague check invites stopping early; a demanding one makes the agent dig further.
3. **Reference in `SKILL.md`**: what the agent cannot infer and every run needs: constraints that hold throughout, the agents, models, and scripts to use, when to stop and ask, and any format that something parses.
4. **Reference files**: material only some runs need, loaded when a pointer in `SKILL.md` sends the agent there.

A skill has no numbered steps, personas, or catalogs of techniques the model would pick anyway. When one thing must exist before another, state the dependency as a property of the result, with its reason ("the test design is written against the approach as the review left it, because an earlier one is orphaned by the review's revisions"). The agent then orders the work itself, and reorders it correctly when a run goes off the usual path.

A skill that runs long keeps its verification checks as tasks or in a file ("register each check as a task and complete it only when its evidence exists"). Long runs get their context summarised, and a list held only in the conversation is lost with it.

Inline what every run needs and move to a reference file what only some runs reach. Whether the agent follows a pointer depends on its wording: state the condition for opening the file ("when the test fails, read `references/…`"), not "see also". Keep a concept's rules and caveats under one heading instead of scattering them.

## Splitting

Each split has a cost, so split only when the cut pays for it:

- **By trigger**: split off a model-invoked skill when a distinct leading word should trigger it, or when another skill needs to reach it.
- **By unit of work**: when the result covers many independent units (every service in an audit, every module in a migration), subagents are worthwhile because each unit gets a clean context. Say so, name the model and any cap, and let the agent choose the split.
- **By sequence**: split a skill when seeing a later part of the result tempts the agent to rush an earlier part. Hiding it only works across a real context boundary, meaning a hand-off to the user or a subagent dispatch. An inline skill call hides nothing.

## Handoffs

When a skill dispatches a subagent, the sender says what the receiver needs in order to act, including its finish line, and the receiver reads the reply for meaning. The dispatching agent checks the evidence behind a subagent's report before accepting it; a confident summary is not evidence. Both sides are prose, following the "Prose, not contracts" rule in `SKILL.md`. When a receiver really must key off a value, structure and prose can sit in one exchange: key the merge on the fields that must match exactly, and let the receiver read the rest for meaning.

Write each obligation on the side that owns it. When only the actor can tell whether it complied, say so plainly. An obligation that only the actor can check, dressed as an external check, teaches the agent that something downstream is watching when nothing is.

## Shape of a skill

- **Opening sentence**: start the body with one plain sentence saying what the skill does differently from the model's default ("`diagnose` keeps digging past the first plausible cause"). Write it as prose, without a label.
- **One leading word**: give the skill one dominant leading word and name it before shipping. If you cannot name it, the skill has no central idea yet.
- **Refusal beside the result**: when a skill exists to prevent one particular rush, put a short refusal beside the part of the result it protects, tied to the leading word ("no verified item, no result"). Placed in a reference file, it is read after the temptation has passed.
- **Verify last**: close the skill with its verification checks under one heading, so the agent's final read of the skill is the list it must satisfy.

## Size

Every line in `SKILL.md` is read on every run, and every reference file costs a hop. A `SKILL.md` past about 150 lines is a sign to move the parts that only some runs need into references. A reference file under about 20 lines is not worth its hop, so inline it when every run needs it; content only some runs need goes to a reference whatever its size.

## Diagnosing a misbehaving skill

- **Stops to ask when it could continue**: the skill does not say when to keep going. State the stop conditions (see "Say when to stop" in `SKILL.md`).
- **Stops early**: first make the verification check sharper, and name the kinds of stop to avoid (pausing for a progress check, handing back part of the result), keeping any approvals the run requires. Only if it cannot be made sharper and you see the rush happen, split to hide the later part, across a real context boundary.
- **Repetition**: the same meaning in several places. Keep it in one place and point to it from the others.
- **Stale layers**: lines added over time that no longer apply, because adding feels safe and removing feels risky. Delete them, and check every line against what the skill does now whenever you edit it.
- **Scripted steps**: a numbered procedure the agent follows even when the run has left the usual path. Replace it with the result each step was for and the check that shows it.
- **Sprawl**: too long even though every line is current and unique. Move rarely needed content into reference files and split by trigger or sequence.
- **No-op**: a line the model would follow anyway, including an intensity word (_be thorough_). Delete it. If work then comes back shallow, see the next entry.
- **Shallow work**: raise `effort` in the frontmatter or the dispatch, or pin a stronger model, before adding instructions; otherwise sharpen the finish line. A line asking for more depth does not change how much the model thinks.
- **Re-check rituals**: a re-check or mid-run review stage that repeats what the final verification covers. Delete it, so the finished work is checked once, against the result.
- **Mandated delegation**: the skill requires subagents or fixes their roles. Say when a subagent is worthwhile, name the model and any cap, and let the agent choose.

---

*Distilled from [writing-for-agents](https://github.com/mattpocock/skills) by Matt Pocock.*
