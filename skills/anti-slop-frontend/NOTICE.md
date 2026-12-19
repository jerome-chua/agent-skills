# Source

This skill is [Hallmark](https://github.com/nutlope/hallmark) by [Hassan El Mghari](https://github.com/Nutlope) and the Hallmark contributors, MIT licensed; see [LICENSE](LICENSE). In this repository it is named `anti-slop-frontend`.

The files are copied from `skills/hallmark/` at commit [`04977e1`](https://github.com/nutlope/hallmark/commit/04977e15f3dfd6ee4b74c887dac3eb52665d6c92) (11 November 2026). All are unchanged except the files listed below.

## Changes from upstream

- `SKILL.md`: the `name` is `anti-slop-frontend`. The `description` also accepts the name anti-slop-frontend, and its example command is `/anti-slop-frontend`.
- `SKILL.md`, `references/flow.md`, `references/redesign.md`: the command `/hallmark` (or `$hallmark`) is `/anti-slop-frontend` (or `$anti-slop-frontend`), and the skill path `skills/hallmark` is `skills/anti-slop-frontend`.
- `scripts/install-hook.mjs`: the pattern that finds the skill's own hook also matches a path through `anti-slop-frontend/scripts/`. Without this change, `--remove` cannot find the hook and each run adds a second copy.
- Image generation is removed, so the skill needs no `TOGETHER_API_KEY` and calls no image API. `SKILL.md` no longer has the "Powered by Together AI" line, the key as a pre-flight signal, or the comp step after the Picks block. `references/flow.md` no longer has the "Comp before build" section or the `imagegen.mjs` note in the harness table. `references/imagery.md` no longer lists generated stills as a picture source, and its section 6 says they are not used; the section number stays because the scripts refer to section 7.

The skill still calls itself Hallmark in its text, its CSS stamp, and its linter, and it still writes its working files to `.hallmark/` in the project. These names are not changed, because the linter checks for them.

## Files not copied

- `agents/openai.yaml`: metadata that only the Codex CLI reads. Claude Code does not use it.
- `references/comp.md` and `scripts/imagegen.mjs`: the image-generation step, which called the Together AI API.
- `scripts/install.mjs`: the upstream installer. It installs the skill into your agent directories under the name `hallmark`.
- `scripts/refcheck.mjs`, `scripts/*.test.mjs`, and `scripts/fixtures/`: used only to develop and test the skill.

The upstream repository also has `site/`, `eval/`, `docs/`, and its own `README.md`; open them there.

To update, copy `skills/hallmark/` from a newer upstream commit, leave out the files listed above, apply the changes listed above again, and change the commit named above.
