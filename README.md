<p align="center">
  <img src="docs/readme/banner.svg" width="100%" alt="The letters wtrm grown as a tall green hedge. A gardener in a straw hat wheels a blue barrow along the row, and the small trees between the letters hop in as it passes, then grow back.">
</p>

<h3 align="center">Clear out your old git worktrees.</h3>

<p align="center">
  Pick the ones you're finished with and wtrm removes them.<br>
  It never touches the main one.
</p>

<p align="center">
  <a href="#use-it"><b>Use it</b></a> &nbsp;·&nbsp;
  <a href="#what-it-wont-remove">What it won't remove</a> &nbsp;·&nbsp;
  <a href="#where-it-stands">Where it stands</a> &nbsp;·&nbsp;
  <a href="https://www.npmjs.com/package/@ljchinnock/wtrm">npm</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Changelog</a>
</p>

## Use it

Run it inside a git repo. There's nothing to install:

```bash
npx @ljchinnock/wtrm
```

<p align="center">
  <img src="docs/readme/terminal.svg" width="100%" alt="wtrm running in a terminal. It lists four worktrees, and one, shop-old-spike, has been unticked to keep it. Below, shop-new-nav is skipped because it has uncommitted changes, shop-fix-login and shop-try-again are removed, and the last line says removed 2, skipped 1, of 3.">
</p>

Everything starts ticked. Use the up and down arrows to move, then:

| Press | To |
|---|---|
| <kbd>space</kbd> | Tick or untick the one you're on |
| <kbd>a</kbd> | Tick them all |
| <kbd>n</kbd> | Untick them all |
| <kbd>enter</kbd> | Remove the ticked ones |
| <kbd>q</kbd> | Stop, and remove nothing |

**To clean every repo at once,** run it from the folder that holds them, such as `~/dev`. It covers each git repo directly inside.

**To keep it around,** install it. The command is still `wtrm`:

```bash
npm install -g @ljchinnock/wtrm
wtrm
```

## What it won't remove

- **The main worktree,** whichever options you use.
- **Anything with uncommitted changes,** unless you add `-f`.
- **Your branches.** Only the worktree's folder goes.

```text
wtrm          pick from a list
wtrm -f       pick from a list, and remove what you pick even with uncommitted changes
wtrm -d       skip the list and remove them all, except any with uncommitted changes
wtrm -d -f    skip the list and remove them all, uncommitted changes included
```

In a script, with no terminal to show the list in, `wtrm` only says what it would remove, and `wtrm -f` removes them all.

Work removed with `-f` is gone for good if you never committed it. Files that git ignores, such as `.env`, go with the folder either way.

## Where it stands

It's made for macOS, Linux and Windows, where it runs through Git Bash. Each change gets a syntax check and a lint on GitHub. The list itself has a scripted test, last run on Linux by hand, and nothing automatic runs wtrm on a Mac or on Windows.

The terminal picture is a real run, redrawn, on a repo made up for it.

## Lorcan was here

wtrm is one of Lorcan’s projects. They all live in a field of ash that keeps the footprints of everyone who walks it. [Come and walk it](https://lorcanwashere.com/#wtrm).
