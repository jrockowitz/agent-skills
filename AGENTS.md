# Shared agent skills

This repository supplies skills to the `drupal_playground` checkout and its worktrees.
Each checkout has two links under `.agents/skills/`:

- `_shared` → `~/Sites/agent-skills/custom`: repository-owned skills and their supporting files.
- `_skills.sh` → `~/Sites/agent-skills/.agents/skills`: third-party skills installed from
  `skills-lock.json`. Installed files are ignored by Git.

On a new checkout or after installed third-party skills have been removed, restore them
from `skills-lock.json` by running this command from `~/Sites/agent-skills`. The files are
already present during normal use, so the command does not need to run each session:

```bash
npx --yes skills experimental_install --agent codex --frozen-lockfile
```

`npx --yes` runs the skills CLI without an installation prompt. `experimental_install`
restores the locked skills; `--agent codex` targets Codex; `--frozen-lockfile` keeps the
existing lock file unchanged.

## Webform skill development

The full Webform issue-fork checkout lives in `sandbox/webform` (ignored by
this repository), on branch `3649084-add-agent-skills` for
[Webform MR !1092](https://git.drupalcode.org/project/webform/-/merge_requests/1092).
`custom/webform` links to `../sandbox/webform/skills`, so all playground
checkouts using `_shared` share the same working copies of these skills.
Edit Webform skills through either path; commit their changes in the Webform
checkout, separately from this repository.

Relative compatibility links preserve paths used by existing sessions:
`custom/webform-security` points to `webform/webform-security`, and
`custom/webform-issue-maintenance` points to `webform/webform-issue-maintenance`.
All three Webform links are ignored by this repository.

To restore this checkout on another machine, run from `~/Sites/agent-skills`:

```bash
mkdir -p sandbox
git clone --branch 3649084-add-agent-skills git@git.drupalcode.org:issue/webform-3649084.git sandbox/webform
ln -s ../sandbox/webform/skills custom/webform
ln -s webform/webform-security custom/webform-security
ln -s webform/webform-issue-maintenance custom/webform-issue-maintenance
```

The `webform-issue-maintenance` skill also requires the shared
`drupalorg-issue-maintenance` skill. That skill retains its existing playground
paths and local workflow conventions. The security skills target Webform 6.3.x only.

A single link to the repository did not expose the nested `drupalorg-cli` skill in a fresh
Codex session. The cause was not established: depth and the hidden `.agents` directory are
both possible factors. The two links expose both groups at the same visible depth. Codex's
[discovery source](https://github.com/openai/codex/blob/main/codex-rs/ext/skills/src/loader/discovery.rs)
handles scan depth and hidden directories; the [skills guide](https://developers.openai.com/codex/skills)
describes discovery locations and symlinks. Verify discovery in a fresh Codex session after
changing the layout.
