# Agent Skills

Personal collection of reusable [Agent Skills](https://skills.sh/), organized by scope/framework.

## Repository layout

```text
global/
  <skill-name>/
    SKILL.md          # General-purpose skills (stowed into ~/.agents/skills/)
laravel/
  <skill-name>/
    SKILL.md          # Laravel project skills (installed per-project via npx skills)
```

## Installing skills into a project

Install a specific skill into the current project's `.agents/skills/` directory:

```sh
npx skills add LaPenna/skills@cruddy-by-design
```

List all available skills in this repository:

```sh
npx skills add LaPenna/skills --list
```

## Stowing global skills

Skills under `global/` are meant to be available globally in `~/.agents/skills/` using [GNU Stow](https://www.gnu.org/software/stow/):

```sh
mkdir -p "$HOME/.agents/skills"
stow -d "$HOME/code/skills" --target="$HOME/.agents/skills" global
```

To apply later additions or removals in `global/`, restow:

```sh
stow --restow -d "$HOME/code/skills" --target="$HOME/.agents/skills" global
```

If you also stow `~/.agents` from a separate dotfiles repository, stow `global` **before** stowing `dotfiles/agents` on a fresh machine so Stow keeps `~/.agents/skills/` unfolded as a real directory.

## Privacy pre-commit hook

Enable the bundled pre-commit hook to guard against accidentally committing local home paths or personal Gmail addresses:

```sh
git config core.hooksPath .githooks
```

Optional extra regex patterns (one per line) can be placed in `.githooks/deny-patterns.local` (gitignored).
