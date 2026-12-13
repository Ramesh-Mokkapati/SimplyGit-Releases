# Simply Git

**A native Windows Git client**, with two-way and three-way comparison and merging built in.

![Simply Git in Basic mode: the History tab](images/history.png)

## Download

**[Download the Simply Git installer for Windows (64-bit)](https://github.com/Ramesh-Mokkapati/SimplyGit-Releases/releases/latest/download/SimplyGit-x64.msi)**, or the
[portable zip](https://github.com/Ramesh-Mokkapati/SimplyGit-Releases/releases/latest/download/SimplyGit-win-x64.zip).

Latest version: **0.5.0**. [All versions](https://github.com/Ramesh-Mokkapati/SimplyGit-Releases/releases).

**Needs:** Windows 10 or 11 (64-bit) and [Git for Windows](https://git-scm.com/download/win), which the installer
downloads for you if it is missing.

## Installing

Run the MSI. It needs administrator rights and installs Simply Git. If Git for Windows or Simply AI is not
installed yet, it also downloads their latest versions and installs them in the background, so they can appear a few
minutes after Simply Git. Without a network, Simply Git still installs. The portable zip installs neither.
The programs are not code-signed yet: if Windows shows *Windows protected your PC*, click **More info**, then **Run
anyway**. AI models are not included; download one in Simply AI Manager.

## Feature guide

| Area | How to use it |
| --- | --- |
| Basic and Advanced mode | **Basic** (for people new to Git) shows only the everyday tasks, in plain words: clone, check out, commit (then an offer to push), get latest and send. It looks like GitHub Desktop: a toolbar with *Current repository*, *Current branch* and the sync button (*Fetch origin*, *Push origin*, *Publish branch*, with when it last fetched), then *Undo*, *Ask* and *Help*; *Changes* and *History* tabs at the top left instead of the sidebar; the Changes view is one list of changed files with check boxes (checked files go into the commit) and a blue *Commit to main* button; History lists commits as two-line rows beside the commit's files and diff. The menus are reduced, and Amend, Sign-off, Co-author and line staging are left to Advanced. **Advanced** shows everything. Switch with the Basic/Advanced button in the toolbar or *View > Basic mode / Advanced mode*; every command stays in the palette either way. A PC with no repositories starts in Basic (setting `ui.level`). |
| Help | `SimplyGitHelp.html` next to the program (from `docs/help/`): every task explained with steps, an example and the equivalent git commands, with Basic and Advanced boxes, search, and a "Basic topics only" switch. **F1** opens the topic for what is on screen; F1 in any dialog, or its **Help** button (form and list dialogs, Clone), opens that dialog's topic. Help > Getting started is a first-day guide. |
| Git Assistant | **Help > Git Assistant (Ctrl+Shift+I)**, or **Ask** on the toolbar: a chat docked at the right, like Copilot Chat, for any Git task. Ask in your own words; the answer gives steps for your situation (branch, changed files, conflicts, commits to get or send, Basic or Advanced mode) and buttons that open the matching Simply Git command or help topic - it never runs anything itself. Suggested questions follow the repository state. With AI (Tools > AI models; local first) the model answers, grounded in the help topics; without AI, or when the model fails, a built-in guide answers from the help. In Basic mode, failure messages offer **Ask for help**. Chats are kept (SQLite, on this PC): **History** reopens, searches, renames and deletes earlier conversations; the last one is restored on start. |
| Resolve conflicts automatically | **Resolve automatically** on the Changes banner (also Branch menu, palette, the conflict toast and the assistant): merges every conflicted file where it is safe (different lines, the same change, spacing-only, import lists, additions on both sides), then the conflicts left go your way, chosen once: AI, keep mine, keep theirs (only those lines), or leave them for the 3-way merge tab. Mine/theirs follow the operation (in a rebase, mine is your commit). A summary shows each file; **Bring the conflicts back** undoes it (`git checkout -m`). Also works for a stash that did not apply cleanly. |
| Tooltips and icons | Every toolbar button, dialog button, Changes-view control, welcome-screen card and sidebar entry explains itself when you point at it. Commands have coloured icons (sync teal, commit green, branches purple, undo orange, danger red...) on the toolbar, in the menus and on the welcome screen, in light and dark variants. |
| History | Virtualized graph with antialiased lanes and ref badges. Filter box: plain text (instant), `author:`, `path:`, `S:` (pickaxe), `G:` (regex), `grep:`, `?question` (AI semantic search). Right-click a commit for checkout, branch, tag, cherry-pick, revert, reset, interactive rebase, fixup, reword, bundle export, and CI checks. **Drag one commit onto another** to cherry-pick, merge, rebase, fixup/squash, or compare. |
| Compare | **Ctrl+Shift+C** or History > Compare: any two commits, branches or tags (or one against the working tree). It shows the commits unique to each side, the changed files with +/- counts, and a full diff. **Only changes since diverged (A...B)** shows what a branch adds. **Ctrl+click** a commit to mark it, then compare it with the selected one. Right-click a commit, branch or tag for *Compare with...*. Open a file or the whole tree in Simply Reconcile, or save the comparison as a patch. |
| Changes | Unstaged and staged lists. In the diff, click, drag or Shift-click lines, then press **S** (stage), **U** (unstage) or **Del** (discard), or use the hunk buttons. Untracked files can be staged line by line too. Commit box with Amend, Sign-off, **AI message**, and Ctrl+Enter to commit. Keyboard: in the diff, the arrows move a line cursor, **Shift+arrows** select lines, **Space** selects the cursor's line (Ctrl+Space adds it). |
| Diff view | Unified or split (Ctrl+D), ignore whitespace (Ctrl+W), word- or character-level highlights, histogram/patience/myers algorithm (Settings). *Open in compare tab* opens the full Simply Reconcile comparison, which also covers images, binaries and documents. |
| Compare tabs | Every comparison opens as a tab next to History / Changes / Virtual lanes, using Simply Reconcile in process. The toolbar has previous/next change and conflict, copy left/right, auto-merge, save, find, report and options; Simply Reconcile' shortcuts (Alt+Down/Up, Alt+Left/Right, Ctrl+S, Ctrl+M, F3, ...) and context menus work inside a tab. Close a tab with Ctrl+F4 or right-click the tab. Tools > *Compare files* compares any two or three files or folders; Tools > *Compare options* opens Simply Reconcile' options (shared with Simply Reconcile.exe). |
| Undo | **Ctrl+Z / Ctrl+Y** undo and redo any Simply Git action: commits, resets, rebases, merges, branch/tag deletion, discards, stash drops. Untracked files are restored too. **Time machine (Ctrl+T)** scrubs through every snapshot and the reflog. |
| Conflicts | Double-click a conflicted file, or **Conflicts (Ctrl+Shift+M)**, to open a **3-way merge tab**: OURS, RESULT (starts as the common ancestor) and THEIRS. *Auto-merge* takes every non-conflicting change and the arrows take a side; **Save & mark resolved** saves and stages the result and returns to Changes. Auto-resolve runs Simply Reconcile' engine, then a whitespace-insensitive merge, then the import/include union rule. Take ours/theirs, Continue, Skip and Abort are also available. **Resolve with AI** (right-click, or the Conflicts window) asks the local model and opens its answer as the RESULT pane of the 3-way merge tab, between OURS and THEIRS, so nothing is written until you review it and press Save & mark resolved. **Shared lessons:** every resolution you save is kept in Simply AI's lesson store (domain `merge-fix`, on this PC, the program's own names replaced by placeholders), and the next AI resolution of the same kind of file is shown the closest earlier ones. Turn it off in Tools > AI models > Options. |
| Rebase studio | **Ctrl+I**: drag to reorder; pick/reword/edit/squash/fixup/drop/split; **Pre-flight** predicts which commits will conflict, without touching the repository. |
| Virtual lanes | **Ctrl+3**: every uncommitted hunk belongs to a lane. Drag hunks between lanes, export a lane to a branch, or export all lanes as a stack. **Push stack + PRs** opens one pull request per lane, each based on the previous lane. AI can suggest a grouping. |
| Branching | Sidebar: double-click to check out (auto-stash), drag a branch onto another to merge or rebase. Worktrees, submodules and LFS panels. |
| Workspaces | **Ctrl+Shift+W**: named groups of repositories. Status overview, plus parallel fetch, pull, push, create branch and checkout across them. |
| Forges | **Ctrl+Shift+R**: list, create (with AI description) and check out PRs/MRs, read and post comments (including line comments), and view CI checks. Supports GitHub, GitLab, Bitbucket, Azure DevOps and Gitea/Forgejo. |
| AI | Local first, through [Simply AI](https://github.com/Ramesh-Mokkapati/SimplyAI-Releases): it picks the model that suits the job and this PC's graphics memory, RAM and disk, and shares running models with PortAssistAI and the other Simply AI applications. See [AI on a new PC](#ai-on-a-new-pc). **Tools > AI models** keeps a list of models and picks one per job (assistant chat, commit messages and pull requests, conflicts, history search; otherwise the default). Providers: Simply AI, Ollama, LM Studio and llama.cpp on this PC; **GitHub Copilot's models** through GitHub Models (your GitHub sign-in, a token with `models:read`, or `GITHUB_TOKEN`); OpenAI (ChatGPT's models); Anthropic (Claude); Google Gemini; Azure OpenAI (`AZURE_OPENAI_API_KEY`); and any OpenAI-compatible service (OpenRouter, Mistral, Groq, xAI, DeepSeek, a gateway). Keys are saved per model in Windows Credential Manager, or come from `OPENAI_API_KEY` / `GEMINI_API_KEY` / `ANTHROPIC_API_KEY`. *Choose model from list* asks the service for its models. **Air-gap mode** (on by default) refuses any non-local endpoint, a Simply AI on another PC included, and asks before a cloud model is chosen. **Cloud fallback** (off by default, as in PortAssistAI): when a local model fails, the configured cloud models with a key are tried in list order. |
| Coding agents (MCP) | `simplygit-cli -C <repo> mcp` is a Model Context Protocol server: Claude Code, GitHub Copilot, Cursor and other agents can read status, history and diffs, manage virtual lanes, stage, commit, branch, check a rebase for conflicts and list stale branches. Every change goes through the undo journal, so Ctrl+Z in the app takes back what an agent did. See [Coding agents](#coding-agents-mcp). |
| Screen readers | The custom-drawn views report themselves to Narrator, NVDA and JAWS (Microsoft Active Accessibility, which UI Automation reads too): toolbar buttons and pickers (pressable, with their shortcuts), repository tabs, each commit in the graph (subject, author, date, SHA, branches) and each diff line ("Added line 12: ..."), with focus following the keyboard. |
| Keys | Generate Ed25519 keys, copy the public key, add `~/.ssh/config` host rules, and enable SSH or GPG commit signing per repository or globally. |
| Bundles | Tools > Export/Import `.gpatch`: working-tree changes, a lane, or a commit range. Optionally encrypted (passphrase) and/or signed (SSH key). |
| Radar | Tools > Conflict radar: lines you changed that were also changed on other remote branches. Its fetch goes into a private namespace (`refs/wingit/radar/*`), so your remote branches, `FETCH_HEAD` and tags are not changed. Background fetching is opt-in (Settings). |
| WSL / SSH | Open `\\wsl.localhost\<distro>\...` and git runs inside the distro, not over 9P. `ssh://host/path` runs git on the remote machine. |
| Toolbar | Repository picker (recent, open, clone, new, open in editor), branch picker (switch, new, merge, rebase, compare, Flow), the smart **Sync** button (below), Stash / Pop, Undo / Redo / Time machine, command search, pull requests, settings, and ☰ with every command by group. A progress strip runs along its bottom edge while git works. The classic ribbon is still available: ☰ > *Classic ribbon* (applies at the next start). |
| Notifications | Results appear as toasts at the bottom right. Anything undoable has an **Undo** button; failures stay until dismissed and keep the full git output behind **Details**; conflicts offer **Resolve**. |
| Sidebar | Filter box for branches, remotes, tags and stashes. Branches named `feature/x` are grouped into folders; branches whose upstream was deleted are dimmed. |
| Welcome | With no repository open: Open / Clone / New cards and the recent repositories. |
| Menu bar | **File** (New repository Ctrl+N, Add local repository Ctrl+O, Clone repository Ctrl+Shift+O, Recent, Remove from list, Options, Exit), **Edit** (Undo/Redo, Cut/Copy/Paste, Find, palette, staging, Commit, Amend, Co-author), **View** (tabs, sidebar, diff options, graph filters, time machine, classic ribbon), **Repository** (Sync/Fetch/Pull/Push, Stash, editor, terminal, Explorer, View on the web, Create issue, remotes, worktrees, submodules, LFS, identity), **Branch** (new, switch, rename, delete, merge, squash and merge, update from default branch, rebase, compare, create pull request, view on the web, Flow, tags, conflicts), **Tools** and **Help** (shortcuts, Git command log, About). Every command in the app is in a menu; shortcuts follow GitHub Desktop where they don't clash. |
| Clone | **File > Clone repository (Ctrl+Shift+O)**. Tabs for GitHub.com, GitHub Enterprise, GitLab, Bitbucket, Azure DevOps, Gitea/Forgejo and URL. **Sign in with browser** (through Git Credential Manager, part of Git for Windows) or **Use a token**; your repositories are listed, newest activity first, with a filter. Pick one (HTTPS or SSH), or paste a URL (`owner/repo` means GitHub). The folder is your last clone folder + the repository's name; options: submodules, latest commit only (shallow), **large repository: choose folders** (a sparse, blobless clone: only the top-level files at first, then the folder picker below), branch. A progress window shows receiving / resolving / checking out with **Cancel**; a cancelled or failed clone removes the half-made folder. A repository link on the clipboard opens the URL tab pre-filled. **Remembered between runs** (in `simplygit.db`): each account's repository list (shown at once and offline, refreshed in the background; Sign out forgets it) and the last 40 cloned URLs (the Repository URL dropdown). |
| Accounts | **File > Accounts** (also in the *Open a repository* list and the palette): the Clone window's sign-in tabs on their own, to sign in or save tokens before you clone anything. A check mark on a tab means you are signed in there; **Done** closes. Sign-ins live in Windows Credential Manager. The Organization box accepts a pasted Azure DevOps address (`https://dev.azure.com/contoso/` -> `contoso`). |
| Sparse checkout | **Repository > Sparse checkout**: select the folders you work in; the others leave the working tree (they stay in the repository, changed files are kept). *Show subfolders too* goes one level deeper; *Check out everything* turns it off. |
| Clean up branches | **Branch > Clean up merged branches**: local branches whose work is already in the main branch - merged, **squash-merged** or rebase-merged (found by comparing patches, as the forges' "Squash and merge" leaves no merge commit) - are listed and preselected; branches whose upstream was deleted or that have been idle for 90 days are listed too, highlighted, and not preselected. One click deletes the selected ones in one step, and Ctrl+Z brings them all back. |
| Sync | One button on the toolbar does the next sensible thing: **Pull 2**, **Push 1**, **Sync ↓2 ↑1** (pull, then push), **Publish branch**, or **Fetch** when everything is up to date. It turns blue when there is something to do; its arrow lists Fetch, Pull (merge/rebase), Push, Sync and Force push. Settings: *Sync button: pull with rebase*. |
| Plain-language errors | Common failures come with the fix: a refused push offers **Sync**, changes in the way offer **Stash**, sign-in problems open **Keys**, an unpublished branch offers **Publish**. |
| Pull requests after publishing | Publishing a new branch to GitHub, GitLab, Bitbucket, Azure DevOps or Gitea offers **Create PR** right away. |
| Launchpad | **Ctrl+Shift+J**: open pull requests and issues from every workspace and recent repository in one list. Open in the browser, open the repository, check out a PR, or **start a branch for an issue** (`feature/123-short-title`). Needs a token per forge (Pull requests dialog). |
| Flow | Branch picker > *Flow*: start/finish **feature**, **release** and **hotfix** branches. Finish merges with `--no-ff`, tags releases and hotfixes (`v1.2.0`), merges back into the development branch and deletes the branch; one Ctrl+Z undoes it all. Uses the git-flow extension's config keys; works with a single main branch too. |
| Graph filters | Right-click a branch in the sidebar: *Show only this branch in the graph* or *Hide from the graph*; History > *Simplify graph (first parent only)*. The graph header says what is filtered; click it to show everything again. |
| File history | **Ctrl+Shift+H** (or right-click a file): every commit that changed the file, following renames, with the change, compare, blame and restore. |
| Image comparison | Right-click an image in Changes or History > *Compare images*: side by side, **onion skin** (opacity slider), **swipe** (drag the line) and **difference** (changed pixels in magenta), with sizes and the number of changed pixels. Also `SimplyGit.exe --compare-images before.png after.png`. |
| Syntax highlighting | Diffs are colored by language (C/C++, C#, Java, JavaScript/TypeScript, Python, XML/HTML, INI, SQL, PowerShell, Batch). Settings: *Syntax highlighting in diffs*. |
| Commit helpers | **Co-author...** adds a `Co-authored-by:` trailer for someone from the history; the repository's `commit.template` fills an empty message; the first commit on a new machine asks for your name and email once. |
| Signed commits | The commit header shows **Verified**, **Signed (key not available)**, **Bad signature** or **Expired** for GPG/SSH-signed commits. |
| Editor | **Ctrl+Shift+E** opens the repository (or, from a file's menu, the file) in your editor: *Editor command* in Settings, else VS Code when installed. |
| Palette | **Ctrl+Shift+P**: fuzzy search over every command plus the selected commit's actions (cherry-pick, revert, reset, branch/tag here, reword, compare...), every branch (checkout, merge, rebase, compare, delete), remote branches, tags, stashes, plugin commands and recent repositories. |
| Shortcuts | **Ctrl+F1** lists them. *Edit keybindings* opens `%LOCALAPPDATA%\SimplyGit\keybindings.json` (`{ "Repository: Fetch all": "Ctrl+Alt+F" }`, `""` removes a shortcut); *Reload* applies it. Plugin commands' `"shortcut"` fields work too. |

### AI on a new PC

Nothing needs to be installed first. The first AI action (a commit message, a PR description, *Resolve with AI*, a `?question`
search) or **Tools > Set up local AI** walks through it, and asks before every download:

1. **Simply AI.** If it is not installed, Simply Git looks up Simply AI's latest GitHub release, says its version and size
   (about 45 MB), and on *Yes* downloads it, checks it against the release's SHA-256 file (a mismatch installs nothing),
   unpacks it into `%LOCALAPPDATA%\Programs\Simply AI\<version>`, records it in Simply AI's `install.json` and starts it.
2. **A model.** Simply AI is asked which models fit this PC for the job. A list shows them with their download size and whether
   they run on the GPU, the GPU and CPU, or the CPU; Simply AI's recommendation comes first (models that would not fit on the
   disk are left out). *Download selected* starts the download in Simply AI, with progress. **Keep downloading in the
   background** closes the window: Simply AI carries on even if Simply Git closes, and every Simply AI application can use
   the model afterwards. Simply AI also pauses downloads while the PC is busy or on battery; the window says so.
3. Then the action runs. Later actions go straight to the model.

From a terminal: `simplygit-cli ai status`, `ai models [task]`, `ai download <model>`, `ai install-simplyai [--to <dir>]`,
`ai resolve <file>` (prints a proposed resolution, writes nothing), `ai learn <file>` (keeps how you resolved a file in your
editor, before marking it resolved, in the shared lessons) and `ai lessons <file>` (the examples the AI would be shown).

### Coding agents (MCP)

`simplygit-cli -C <repository> mcp` speaks the [Model Context Protocol](https://modelcontextprotocol.io) on stdin/stdout. To add it
to Claude Code:

```
claude mcp add simplygit -- "C:\Program Files\Simply Git\simplygit-cli.exe" -C C:\src\myrepo mcp
```

(other agents take the same command in their MCP settings). Tools: `status`, `log`, `diff`, `show_commit`, `lanes`, `lane_create`,
`lane_assign`, `lane_export`, `lanes_export_stack`, `stage`, `unstage`, `commit`, `create_branch`, `checkout`, `rebase_preflight`,
`conflicts`, `stale_branches`, `journal` and `undo`. Read-only tools are marked so agents can run them without asking;
the others are marked as changes, and each one is a journal entry the person can undo. `simplygit-cli mcp-call <tool> [json]`
runs one tool from a terminal.

### Plugins

Drop JSON manifests in `%LOCALAPPDATA%\SimplyGit\plugins\` or `<repo>\.simplygit\plugins\` (the older `.wingit\plugins` still works):

```json
{
  "name": "Team rules",
  "commands": [ { "title": "Open in VS Code", "run": "code \"{repo}\"" } ],
  "linters": {
    "commitMessage": "^(feat|fix|docs|chore|refactor|test)(\\(.+\\))?: ",
    "commitMessageHint": "Use Conventional Commits",
    "branchName": "^(feature|bugfix|hotfix)/[a-z0-9-]+$"
  }
}
```

Placeholders: `{repo}` `{branch}` `{sha}` `{file}`. Commands run as ordinary processes, so install only
manifests you trust. Commands that come with a repository (`<repo>\.simplygit\plugins`) load only after you allow
them; the answer is remembered until the manifests change. Linters are regular expressions checked at commit,
branch-create and rename time, and always apply.

## Security and privacy

- No telemetry, no account, and no network access except git fetch/pull/push you start. The exceptions are
  forge calls you make, AI calls to a non-local endpoint after you turn air-gap mode off, and the opt-in
  background radar fetch. Conflict lessons go only to the Simply AI on this PC.
- Forge tokens and AI keys are stored only in Windows Credential Manager (`SimplyGit:*`; older `Simply Git:*` entries move over on first use), never in files.
- Destructive actions ask for confirmation (configurable) and always snapshot into the journal first.
  Force pushes use `--force-with-lease`. Branch and tag create/delete/rename snapshot refs only (fast); untracked
  files larger than `journal.maxUntrackedMB` (default 50) are left out of working-tree snapshots.
