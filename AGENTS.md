# 30 Days of Code

Before working, read and follow
[Spellbook's `AGENTS.md`](https://git.gaulke.xyz/nick.gaulke/spellbook/-/blob/main/AGENTS.md)
and applicable steering files under its `.agents/` directory, following their
links as needed. Do not assume linked guidance is loaded automatically; report
any inaccessible guidance.

- Each `Day N/` directory contains a challenge README and solution, primarily
  in C or C++. Read both before editing, and keep changes scoped to the
  affected day unless shared behavior requires a root-level change.
- CI is configured in [`.gitlab-ci.yml`](.gitlab-ci.yml) and
  [`.gitlab/test.yml`](.gitlab/test.yml), which includes the shared
  `components/core/test@0.1.3` component. Check that component's definitions
  for CI behavior; this repository does not define a project-wide build or
  test command.
