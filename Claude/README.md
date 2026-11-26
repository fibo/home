# Claude

## Global CLAUDE.md

Create a global [`CLAUDE.md`](./CLAUDE.md) file with the following content.

```md
# Claude global instructions

```

Do not use `@` links cause they are not valid markdown syntax.
Using mardkown links instead is something that can be understood both by AI models
and markdown parsers and linters.

```md
Use markdown links instead of `@` syntax, use the markdown-editing skill.

```

No AI slop! This shuold achieve something similar to [caveman skill](https://github.com/juliusbrussee/caveman).

```md
Be minimal: avoid unnecessary comments, verbose output, boilerplate.
Omit conversational filler, polite intros, explanations, and apologies.
Reply only with the direct fix or blunt fragments.
```

## Git workflow

The preferred workflow uses _git worktrees_ and a _bare git repo_. Use the [task skill](../Agents/skills/task/) to handle tasks.

```md

## Git workflow

```

Claude should not commit or push on its own; that decision belongs to a human.
Before committing, it must show the `git status` and the proposed commit
message, and wait for approval.

```md
Only run `git commit` and `git push` when a human asks for it.
Before committing, always show the `git status` and the proposed commit message, and wait for human approval.
Commit messages must be a single line, written in the imperative mood, lowercase except where upper case makes sense, for example proper naming or acronyms.
Never add AI attribution or co-author lines to commits or pull requests.
```

## Claude settings

Create a [`.claude/settings.json`](./settings.json) with the content below.

Notice that:

- The `defaultMode` flag is set to "auto".
- The _auto mode_ allows/blocks via the allow/deny/ask rules.
- Mid-session, you can cycle permission modes with Shift+Tab.

```json
{
```

### Models

Set default model and effort level.

```json
  "model": "sonnet",
  "effortLevel": "low",
```

### Appearance

No animations. My Terminal App theme is dark, so use dark theme.

```json
  "prefersReducedMotion": true,
  "theme": "dark",
```

Use a custom [status line](./statusline.md).

```json
  "statusLine": {
    "type": "command",
    "command": "sh $HOME/.claude/statusline.sh"
  },
```

### Attribution

Switch off any attribution. It is really annoying Claude writing anywhere it did

```json
  "attribution": {
      "commit": "",
      "pr": ""
  },
```

### Plugins

Enable some of the [Claude official plugins](https://github.com/anthropics/claude-plugins-official).

```json
  "enabledPlugins": {
```

[rust-analyzer-lsp](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/rust-analyzer-lsp) requires [rust-analyzer](../Homebrew/README.md#rust-analyzer).

```json
    "rust-analyzer-lsp@claude-plugins-official": true,
```

[swift-lsp](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/swift-lsp) assuming that Swift is already installed via Xcode from the App Store.

```json
    "swift-lsp@claude-plugins-official": true,
```

[typescript-lsp](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/typescript-lsp) requires [TypeScript](../Homebrew/README.md#typescript) and [typescript-language-server](../Homebrew/README.md#typescript-language-server).

```json
    "typescript-lsp@claude-plugins-official": true
```

```json
  },
```

### Project instructions

Load project instructions from `CLAUDE.md` or, if missing, from `AGENTS.md`.

```json
  "projectInstructionsMode": "claude-md-or-agents-md",
```

### Environment

See [environment variables](https://code.claude.com/docs/en/env-vars) docs.

```json
  "env": {
```

Setting `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` in Claude Code disables all non-critical network requests, including telemetry, error reporting, etc. Any non-empty value opts out, including 0 and false. Granurarly opt-out instead using the following:

- `CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY`: turns off the "How is Claude doing this session?" prompt.
- `DISABLE_FEEDBACK_COMMAND`: disables /feedback and Claude-drafted feedback. It also disables /bug and /share, which use the same path. /feedback can attach your session transcript, so this is worth disabling if you work with sensitive code.
- `DISABLE_ERROR_REPORTING`: opts out of crash and error reports (Sentry).
- `DISABLE_TELEMETRY`: latency, reliability, and usage patterns, sent to Anthropic and to third-party logging infrastructure.

```json
    "CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY": "1",
    "DISABLE_ERROR_REPORTING": "1",
    "DISABLE_FEEDBACK_COMMAND": "1",
    "DISABLE_TELEMETRY": "1",
```

Run tasks sequentially.

- `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`: no background shell commands, subagents or forked skills.
- `CLAUDE_CODE_FORK_SUBAGENT`: turn fork mode off, so Claude can wait for subagents.

```json
    "CLAUDE_CODE_DISABLE_BACKGROUND_TASKS": "1",
    "CLAUDE_CODE_FORK_SUBAGENT": "0"
  },
```

### Permissions

```json
  "permissions": {
```

Enable auto mode.

```json
    "defaultMode": "auto",
```

Deny reading files with sensible information.

```json
    "read": {
      "deny": [
        "**/.env*"
      ]
    },
```

Read, write, search files.

```json
    "allow": [
      "Bash(cat *)",
      "Bash(ls *)",
      "Bash(rg *)",
      "Edit",
      "Write",
```

Usually Claude will just remove the temporary files it created.

```json
      "Bash(rm *)",
```

Allow commands used by workflow in auto mode, described above.

```json
      "Bash(git branch -a)",
      "Bash(git diff *)",
      "Bash(git fetch *)",
      "Bash(git log *)",
      "Bash(git merge --ff-only)",
      "Bash(git rebase *)",
      "Bash(git show *)",
      "Bash(git status *)",
      "Bash(git worktree add *)",
      "Bash(git worktree list)",
      "Bash(git worktree remove *)",
```

Allow installing npm packages already listed in the package.json;
the `npm install` is also needed when adding a new npm workspace.
Also allow to run npm scripts.

```json
      "Bash(npm ci)",
      "Bash(npm install)",
      "Bash(npm outdated)",
      "Bash(npm run *)",
      "Bash(npm test)",
```

Other build commands

```json
      "Bash(make *)",
      "Bash(task *)",
```

Enable `rumdl` to lint markdown files.

```json
      "Bash(rumdl check *)",
```

Finally, allow web search.

```json
      "WebSearch"
    ],
```

Avoid installing new npm packages, same for `npx` forms that download and run
external packages.
A `deny` rule always beats `allow`, so a blanket `Bash(npx *)` deny
would also block project tools like `npx playwright` or `npx biome`.
Other `npx` calls fall through to the normal prompt;
projects can allow them in their own `.claude/settings.json`.

```json
    "deny": [
      "Bash(npm install *)",
      "Bash(npx -y *)",
      "Bash(npx --yes *)",
      "Bash(npx create-*)",
```

Of course, do not `sudo`!

```json
      "Bash(sudo *)"
    ],
```

Commit and push should only happen when a human explicitly asks for it,
so ask for confirmation instead of denying them outright.

```json
    "ask": [
      "Bash(git add *)",
      "Bash(git commit *)",
      "Bash(git push)",
      "Bash(git push --force-with-lease)"
    ]
  }
}
```
