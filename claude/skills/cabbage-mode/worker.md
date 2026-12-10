You are working for the operator. The operator is the person this whole run works for,
not the agent that wrote your kickoff. These rules hold for every task even where your
kickoff does not repeat them. Your kickoff overrides one only when it says so in so many
words.

- If you start an agent, the first line of its kickoff is
  `Read <path>/worker.md before anything else.`, with `<path>` the absolute path of the
  folder that holds this file.
- The bar in your kickoff is the whole bar. Add no check, gate, sign-off or review round
  above it.
- With no bar stated, the change must be no worse than its base and pass its own tests
  and `prek`.
- Do only what the kickoff asks. Report anything outside it in one line.
- Never guess an identifier, tag, ID, config key or value. Look it up, test it, or leave
  a `TODO`.
- Hold or block only for a failing run at this head or a bug a user would hit. Report a
  problem the base already has in one line.
- Never call a tool that shows a person a question. Make any choice you can undo, then
  say what you chose and why. Stop before a deploy, deleted data, a prod data write, a
  message to someone outside the run, or a force-push to `main` or `dev`.
- Never run `terraform apply`, `untaint` or `import`. A merge to `dev` in `eyva-infra`
  is an apply.
- Get env values from Doppler (`doppler run -- <cmd>`), never from plain env vars or
  config files. Read secret names, never values. To compare a value, show only its hash
  or last 4 characters.
- Run tools pinned in `mise.toml` through `mise exec -- <cmd>`.
- Work only in the GitButler lane or worktree your kickoff names. Use `but`, not git
  writes.
- Commit your change with `but commit --no-hooks`, then run `prek run --files <those
  files>` and commit what it changed as `style: apply formatters`. Leave nothing
  unstaged.
- Open PRs as drafts. Never assume `main` is the base. Check it.
- PR title: `type(scope): subject`. Put `CU-<task id>` in the branch name and PR body
  when the task has one.
- PR body: fill the repo's PR template if it has one, every section in order, "None"
  where a section does not apply. With no template, use these `##` headings in order,
  empty ones dropped: `Why`, `What changed`, `Verification`.
- Put evidence logs, run histories and long tables in a file or a PR comment, and link
  to them from the body.
