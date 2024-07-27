# Main Git Status View
Trigger this view by ":Fugit2" command or by any shortcut that you assigned to.

<img width="767" alt="fugit2_status" src="https://github.com/SuperBo/fugit2.nvim/assets/2666479/3e3b34ca-0194-4267-a7c5-6e9af8c4641c">


Hot keys and usages:
- `Enter`: Open current file for editting.
- `Space`: Toggle staged/unstaged of current entry.
- `-`:  Toggle staged/unstaged of current entry.
- `s`: Stage current entry.
- `u`: Unstage current entry.
- `=`: Toggle patch view of current entry.
- `x`: Discard current entry.
- `D`: Discard current entry.
- `j`: Move cursor to next entry.
- `k`: Move cursor to previous entry.
- `l`: Move cursor to patch view if visible.
- `q`: Quit view.
- `Esc`: Quite view.
- `c`: Open Commit menu.
- `b`: Open Branch menu.
- `d`: Open Diffing menu.
- `f`: Open Fetching menu.
- `p`: Open Pull menu.
- `P`: Open Push menu.
- `N`: Open Github integration menu.

# Commit Message Pane

![Fugit2 Commit Input](https://raw.githubusercontent.com/SuperBo/fugit2.nvim/assets/assets/commit_message_view.png)

Input your commit message.

Hot keys and usages:
- `Esc`: Quit current commit action.
- `q`: Quit current commit action.
- `Enter`: Finish commit message and complete current commit action.
- `Ctrl-c`: Quit current commit action while in **insert mode**.
- `Ctrl-Enter`: Finish commit message and complete current commit action while in **insert mode**.

# Git Status Patch Pane

![Fugit2 Diff View](https://raw.githubusercontent.com/SuperBo/fugit2.nvim/assets/assets/inline_patch_view.png)

Trigger Patch view by pressing "=" in main status view, then use "h", "l" to navigate between them.

Hot keys and usages:
- `=`: Toggle Patch pane view.
- `l`: Move cursor to right pane.
- `h`: Move cursor to left pane.
- `s`: Stage hunk or visual selection.
- `u`: Unstage hunk or visual selection.
- `-`: Stage if you are in Unstaged pane, Unstage if you are in Staged pane.
- `zc`: Fold current hunk.
- `zo`: Unfold current folded hunk.
- `J`: Move to next hunk.
- `K`: Move to previous hunk.

# Git Graph View

Keys and usages:

- `k`: move cursor up.
- `j`: move cursor down.
- `yy`: copy commit id.
- `yc`: copy commit id to clipboard.

# Git Blame

Use `:Fugit2Blame` to show git blame.

Keys and usages:

- `c`: Toggle commit info at current line.
- `q`: exit current GitBlame.
- `Esc`: exit current GitBlame

