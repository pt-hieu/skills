# Template: code map

> Applies to every repo. The map is written from the repo's own tree, and every path it names exists in the repo.

`CODE_MAP.md` shows an agent where to go for a task, so it opens the right file first. Its reader is an agent that has the repo checked out and holds a request in Brian's words. Before it searches the code, it searches the map for those words and reads only the lines that match, so the rest of the map costs it no context. A fact helps that reader only when it sits on a line the reader's word finds, makes sense without the lines around it, and names a path the reader can open.

## Sections

The map holds these sections, in this order, so an agent that has used one map knows where to look in the next. A section the repo has nothing for is left out.

- **Areas.** Each top-level directory, and each subdirectory an agent would visit for a different reason, with what lives there and the task that brings an agent to it. In a monorepo, each package is an area with its own subareas. A directory whose children an agent has to choose between, such as a components or screens folder, gets a line for each child, because a bare folder line sends the agent to `ls` and then to guessing.
- **Entry points.** The files where execution starts or is wired together: the app's main, the route table, CLI commands, workers, and the build, test, and formatter configs.
- **Where to go for a task.** The changes this repo sees most, each with every file the change touches: the files to edit, the place it is registered, the files that consume it and have to follow, its tests, the command to run afterwards, and any step in another repo. For example "add an API route: the handler goes in `src/routes/`, is registered in `routes` in `src/routes/index.ts`, is called from `src/lib/api.ts`, and is tested in `src/routes/__test__/`". Each task line starts with the task's name in bold and a colon (`- **Add an API route:**`), and a task whose files do not fit one line takes several, each starting with the same name. A search for the name then returns the whole task, and `rg -o '^- \*\*[^*]+' CODE_MAP.md` lists the tasks the map knows.
- **Paths you can predict.** A naming convention that gives a file's path from what the file holds, such as one folder per component or one file per route, and the convention that gives a test's path from the file it tests. Where tests follow no convention, the directories that hold them are listed. When `CODING_STANDARDS.md` states the convention as a rule, the map gives the path pattern and the rule stays in `CODING_STANDARDS.md`.
- **Commands.** The command that checks, tests, formats, builds, runs, and deploys each package, with the directory it runs from, and any command that regenerates a file. A monorepo lists them per package, because the root manifest shows only the root's scripts.
- **Other repos.** Each place this repo's work continues in another of Brian's repos (its infrastructure, a design system it installs from, a service it calls), with the path there and the task that sends an agent to it.
- **Places to skip.** Vendored directories that a search will hit, directories whose names point to the wrong thing, and the files `.ignore` lists, because a search finds those only with `--no-ignore`.

## Lines

Each line states one fact about one path or area. An agent pulls a fact out of the map with a search, and a search returns whole lines, so a line that covers ten files returns all ten.

- **A line stands alone.** A match comes back without its heading or the lines around it, so each line says by itself what its section would have said: a line under "Places to skip" says to skip the path, a command's line says what the command is for and where it runs, and a child's line gives its full path.

- **A line says what the path does not.** A file's line says what the file decides ("which HTTP statuses count as transient"), and a line that only restates the file's name is left out, as is a listing of files one glob finds; `ls` gives the agent those faster than the map.
- **A line names the symbols.** The exported functions, types, and constants a task would search the code for are on the file's line by name (`judgeGoogleRequest` in `worker/google-proxy.ts`), because a description of the behaviour leaves the agent to grep for the name.
- **A line uses the words of the request.** Brian asks in the words he sees: a screen's name, the label on a button, a term from `GLOSSARY.md`. A line about anything he can see or name carries those words beside the code's own, because the agent searches the map for the word in the request, and a line that says "the names the screens show" is not found by "category".
- **A line names what must follow.** Where a change to a file has to be carried into the files that import, call, or style against it, the line names them, because the definition alone does not show who depends on it.
- **A path opens as written.** Every path is written in full from the repo root, with no elided segments and no bare filenames, so an agent in any directory can open it. A pattern marks its variable part in angle brackets (`src/components/<name>/`). A URL route starts with `/`, and a path in another repo is written from `~/projects/`, so neither reads as a path in this repo.

**Existing file** — check every path it names against the tree. A path that moved is updated, a path that is gone is removed with its line, and an area, entry point, task, command, or other-repo pointer the map lacks is added. A line that meets the rules above stays as written; one that falls short of them is rewritten to meet them.

**Agent instruction file** — give `CLAUDE.md` (or `AGENTS.md`) this block, beside the `CODING_STANDARDS.md` pointer, in place of any pointer to `CODE_MAP.md` already there:

`CODE_MAP.md` says where things live in this repo, one fact per line, and it is searched, not read through. Before searching the code, run one case-insensitive `rg` over the map for the words of the request (the thing's name as Brian says it, a label on screen, a symbol, a path), in a call of its own, because a code search sent alongside it cannot use the answer. Open the paths the matching lines name. For a change, `rg -o '^- \*\*[^*]+' CODE_MAP.md` lists the tasks the map knows, and a search for a task's name returns every file that change touches. When no line answers, search the code, then add the line that would have answered. A brief to a subagent that will work in the code carries this instruction. A change that adds, moves, or removes a directory, an entry point, or a path the map names updates the map in the same commit.
