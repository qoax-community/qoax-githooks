# Agent instructions

## Agent skills

`skills-lock.json` pins the skills in `.agents/skills`, and `.claude/skills` has
a symbolic link to each one. Do not edit a skill from
[qoax-community/qoax-agent-skills](https://github.com/qoax-community/qoax-agent-skills)
here. Change it in that repository.

Eight pull request skills start only when a person names them: `babysit-pr`,
`council`, `file-pr`, `full-send`, `full-stop`, `modernize`, `sol-loop` and
`takeover`. In Claude Code, type `/file-pr`. In Codex, type `$file-pr`.

To update the skills, change them in qoax-agent-skills first. Then run this
command in the root of this repository, on a computer that has a `~/.claude`
directory, and commit the changes in `.agents/skills` and `skills-lock.json`:

```sh
DISABLE_TELEMETRY=1 npx skills@1.7.3 update -p -y
```

Without `DISABLE_TELEMETRY=1`, the skills CLI sends usage data to skills.sh.

On Windows, turn on Developer Mode, then clone with
`git clone -c core.symlinks=true URL`. Without symbolic links, Claude Code loads
none of the skills. To repair a clone, run `git config core.symlinks true`,
`rm -r .claude/skills` and `git checkout -- .claude/skills`.
