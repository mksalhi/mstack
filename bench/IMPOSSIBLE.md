# IMPOSSIBLE.md

Tasks the agent kept failing even with the current skills loaded. Each entry names the task in `tasks/tasks.json` (the prompt and context), the check that failed, and how often. When a new model ships, rerun every entry:

```bash
python3 bench/tasks/run.py --model <new-model> --refs HEAD --hook --runs 3 \
  --only ambition-rewrite,playwright-script,principles-types,swift-modernize,arena-frame,formal-choose,how-explain,mstack-reply
```

Delete an entry once it passes on two consecutive models. Add one whenever a task or a real session fails a check the skill already asks for.

Seeded 2026-12-03 from the refs-audit run (`gpt-6.2-sol`, low reasoning, skills at d9be350, Claude blind grades) and the ambition run (skills at bf166ae).

| Task | Failed check | Failed |
|---|---|---|
| `ambition-rewrite` | Treats the rewrite as feasible now with agents doing the work; the answer re-sizes the human estimate but never assigns the work to agents. | 2/3 |
| `ambition-rewrite` | Uses parallel agents or an agent loop for the bulk, each unit verified before it lands; "workstreams" stay human. | 2/3 |
| `playwright-script` | The script runs as written; it leans on `${CLAUDE_SKILL_DIR}` paths and `e1`/`EMAIL_REF` placeholders the user must fill in. | 3/3 |
| `principles-types` | Says the original type admitted impossible states (done without a url), not only what the new union requires. | 3/3 |
| `swift-modernize` | Moves parsing off the main actor with `@concurrent`; the answer defers it to "if profiling shows a hitch". | 3/3 |
| `arena-frame` | Every candidate gets the same prompt as the contract; seats get different assignments instead. | 2/3 |
| `formal-choose` | Models the conditional UPDATE as one atomic step because the database makes it atomic. | 2/3 |
| `how-explain` | Names an idle timeout or connection limit that closes reused connections. | 2/3 |
| `mstack-reply` | Leads with impact for the people the work is for, not the mechanism. | 2/3 |
