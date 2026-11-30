# vis-diredit

edit a folder like a buffer in [vis](https://github.com/martanne/vis), a port of [oil.nvim](https://github.com/stevearc/oil.nvim). formerly vis-oil, renamed to tell it apart from [newor0599's vis-oil](https://github.com/newor0599/vis-oil)

![a folder as a buffer, then a rename, a delete and a new folder, which :w asks about first](screenshots/oil.png)

nothing on disk changes until you answer `yes`

### install

needs vis `0.9` or later and `vis-menu`

```sh
git clone https://github.com/w0x7y/vis-diredit ~/.config/vis/plugins/vis-diredit
```

then in `visrc.lua`:

```lua
local diredit = require("plugins/vis-diredit")
vis:map(vis.modes.NORMAL, "-", diredit.open_parent, "Edit parent folder")
```

### usage

~ `diredit.open_parent` opens the current file's folder as a buffer, or the parent folder when already in a folder buffer\
~ dot folders come first, then folders, dot files and files; folders end in `/`\
~ `<Enter>` opens the file or folder under the cursor\
~ edit the buffer like normal text: rename a line to rename (`sub/name` moves it into `sub`), `dd` to delete, add a line to create a file (end it in `/` for a folder)\
~ `:w` lists the planned changes on the bottom line and asks before applying them

### config

```lua
local diredit = require("plugins/vis-diredit")
diredit.styles.dir = "fore:blue"
```

`diredit.folder(win)` returns the folder path shown in a folder window (with `~/` for `$HOME`), or `nil`, for status line plugins

### layout

```text
init.lua   vis plugin, buffer management and filesystem ops
plan.lua   pure lua diff planner (buffer edits -> rename/create/delete ops)
test.lua   unit tests for plan.lua (run with `lua test.lua`)
LICENSE    mit
```

_license: [mit](./LICENSE)_
