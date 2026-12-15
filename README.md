# wtrm

Delete git worktrees for the current repo

<img width="510" height="271" alt="image" src="https://github.com/user-attachments/assets/d59618bc-dae0-4333-9408-adc5d3e66f9b" />


## Usage

```bash
npx @ljchinnock/wtrm          # interactive picker
npx @ljchinnock/wtrm -f       # allows deleting dirty worktrees
npx @ljchinnock/wtrm -d       # skip the picker, delete everything, skipping dirty ones
npx @ljchinnock/wtrm -d -f    # skip the picker, delete everything, forcing dirty ones too
```

Run it from a directory that isn't a git repo (e.g. `~/dev`) and it covers every git repo directly inside it, so you can clean all your repos at once.

Or install globally - the command itself is still just `wtrm`:

```bash
npm install -g @ljchinnock/wtrm
wtrm
```

## Lorcan was here

wtrm is one of Lorcan’s projects. They all live in a field of ash that keeps the footprints of everyone who walks it. [Come and walk it](https://lorcanwashere.com/#wtrm).

## Platforms

macOS, Linux, and Windows. On Windows this runs through Git Bash
