# Treespeak

Treespeak draws a git repository as a growing plant. Directories are branches, files are leaves sized by the lines written in them, hotspots are marked by churn, and growth is shown since a start date.

It ships as a Claude Code plugin: a skill plus an MCP server that answers architecture questions (fat files, thin or fat directories, hotspots, what grew since the start).

## Install

    claude plugin marketplace add NivDvir/treespeak
    claude plugin install treespeak@treespeak-marketplace

To update after a new version:

    claude plugin marketplace update treespeak-marketplace
    claude plugin update treespeak@treespeak-marketplace

Then ask Claude to "show this repo as a tree" or "start Treespeak".

## Reading the tree

- **Branches** are directories; **leaves** are files. A leaf's size is its written lines.
- A leaf wears its technology's brand: TypeScript's blue TS, Python's blue and yellow, Angular's red shield, and many more.
- A limb's wood takes the colour of what it is mostly made of.
- **Hollow leaves** are generated, vendored or data files.
- **Leaf outline** shows git state: green added, orange modified, blue moved, red deleted. An untouched leaf is faded.
- **Red rim**: a file over the warning line count. **Orange dashes**: a hotspot (churn × size).
- **Green tint**: growth since the start date.
- Hover (or tap) for names; click a branch to focus it, Escape to go back up.
- The **file tree** button adds a classic directory list next to the drawing, linked by hover both ways.

## MCP tools

| Tool | What it does |
|---|---|
| `tree_start` | Start the live viewer and return its URL |
| `tree_status` | Is a viewer running, and on which port |
| `tree_stop` | Stop the viewer |
| `tree_snapshot` | The facts alone: fat files, thin/fat directories, hotspots, growth |
| `tree_export` | Write the drawing to a PNG (needs Chrome or Chromium) |
| `tree_init` | Propose a `.treespeak.json` for the repository |

## Configuration

An optional `.treespeak.json` at the repository root sets the `port` (default 8770), the `start` date for growth, the `trunk` name, directories to `skip`, and the thresholds `warn_lines` (default 400) and `leaf_cap` (default 24). `tree_init` proposes one for you.

## More

- Full documentation: [README](https://github.com/NivDvir/treespeak#readme)
- License: PolyForm Noncommercial 1.0.0