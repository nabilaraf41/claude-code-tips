# claude-code-tips

Small Claude Code tips I actually use. One a day, short, no fluff.
If one saved you time, a star helps. If you know a better one, open a PR.

## Find a tip

**Everyday use**
- [Keep CLAUDE.md short](#1-keep-claudemd-short)
- [Have both CLAUDE.md and AGENTS.md? Link them](#25-have-both-claudemd-and-agentsmd-link-them)
- [Pick up where you left off](#2-pick-up-where-you-left-off)
- [Point at files with @](#4-point-at-files-with-)
- [Interrupt early](#5-interrupt-early)
- [/clear between tasks](#6-clear-between-tasks)
- [Don't come back to a huge chat after a break](#28-dont-come-back-to-a-huge-chat-after-a-break)
- [Plan before big changes](#7-plan-before-big-changes)
- [Run a shell command yourself](#8-run-a-shell-command-yourself)
- [Stop the permission prompts for safe commands](#10-stop-the-permission-prompts-for-safe-commands)

**Commands, skills and plugins**
- [Use it in scripts](#3-use-it-in-scripts)
- [Make your own slash commands](#9-make-your-own-slash-commands)
- [Install plugins from any GitHub repo](#11-install-plugins-from-any-github-repo)
- [Personal skills vs project skills](#12-personal-skills-vs-project-skills)
- [Don't install 30 plugins](#13-dont-install-30-plugins)
- [Ship a slash command with your tool](#15-ship-a-slash-command-with-your-tool)
- [Run `claude plugin validate` before you share a plugin](#18-run-claude-plugin-validate-before-you-share-a-plugin)
- [Point plugin commands at `${CLAUDE_PLUGIN_ROOT}`](#19-point-plugin-commands-at-claude_plugin_root)

**Staying safe**
- [Read a stranger's pull request before you run it](#14-read-a-strangers-pull-request-before-you-run-it)
- [Fake secrets in tests: build them at run time](#16-fake-secrets-in-tests-build-them-at-run-time)
- [Tell a slash command what never to print](#17-tell-a-slash-command-what-never-to-print)
- [Before a big delete, ask for the list](#27-before-a-big-delete-ask-for-the-list)

**Testing**
- [Look at a screenshot, not only at the numbers](#20-look-at-a-screenshot-not-only-at-the-numbers)
- [Give it a fake database to test with](#21-give-it-a-fake-database-to-test-with)
- [Break the check, then see if the test notices](#22-break-the-check-then-see-if-the-test-notices)
- [Make it prove a number before you publish it](#23-make-it-prove-a-number-before-you-publish-it)
- [Compare old and new on a real project](#24-compare-old-and-new-on-a-real-project)
- [A new test has to fail first](#26-a-new-test-has-to-fail-first)
- [Try your parser on 100 real files](#29-try-your-parser-on-100-real-files)

## 1. Keep CLAUDE.md short

Claude Code reads `CLAUDE.md` from your project root at the start of every session.
Put only rules it keeps getting wrong: how to run tests, what never to touch, naming.
A 500-line CLAUDE.md eats context every single session.

## 2. Pick up where you left off

```
claude -c      # continue the last conversation in this folder
claude -r      # pick an older one from a list
```

## 3. Use it in scripts

```
claude -p "summarise the last 5 commits" 
git diff | claude -p "write a commit message for this"
```

`-p` prints the answer and exits. Good for git hooks and CI.

## 4. Point at files with @

`explain @src/auth.py` pulls that file in directly, so it doesn't have to search for it.

## 5. Interrupt early

Press `Esc` the moment it heads the wrong way. Press `Esc` twice to jump back and edit an earlier message.
Cheaper than letting it finish and undoing.

## 6. /clear between tasks

Old context from the last task confuses the next one. `/clear` gives a clean start.
`/compact` keeps a summary instead, if you still need some of it.

## 7. Plan before big changes

`Shift+Tab` cycles the modes. In plan mode it reads and proposes, but doesn't edit until you say yes.

## 8. Run a shell command yourself

Start a line with `!` (like `!git status`) to run it straight away. The output lands in the chat, so Claude sees it too.

## 9. Make your own slash commands

Drop a markdown file in `.claude/commands/`, e.g. `.claude/commands/review.md`, and it becomes `/review`.
Write the prompt you keep typing once.

## 10. Stop the permission prompts for safe commands

In `.claude/settings.json`:

```json
{
  "permissions": {
    "allow": ["Bash(npm test:*)", "Bash(git status)"]
  }
}
```

Only allow read-only or safe commands. Never a blanket `Bash(*)`.

## 11. Install plugins from any GitHub repo

```
/plugin marketplace add owner/repo
/plugin install name@marketplace
```

A repo with a `.claude-plugin/marketplace.json` works as its own marketplace. Handy for sharing your team's commands.

## 12. Personal skills vs project skills

A skill is a folder with a `SKILL.md` in it.

```
~/.claude/skills/my-skill/SKILL.md    # yours, works in every project
.claude/skills/my-skill/SKILL.md      # this project only, commit it and the team gets it
```

The `description` at the top is what Claude uses to decide when to load it, so say when to use it, not just what it is.

## 13. Don't install 30 plugins

Every installed skill puts its name and description in front of Claude in every session, used or not.
Keep the few you use each week and remove the rest. `/context` shows what is filling the window.

## 14. Read a stranger's pull request before you run it

Ask Claude to go through the diff first: which files changed, any new imports, network calls, workflow edits or hidden characters.
Only check out and run the branch after that. Running the tests of a bad PR already runs its code.

## 15. Ship a slash command with your tool

If your repo has `.claude-plugin/plugin.json` and a `commands/` folder, people can install it with `/plugin marketplace add you/repo`.
Write the command as instructions, not just "run X": say what to show, what to ask before changing files, and what never to print.

## 16. Fake secrets in tests: build them at run time

If a test needs a key-shaped string, write `"gh" + "p_" + "a1B2" * 9` instead of the whole token.
GitHub push protection and secret scanners (including your own) won't flag the file, and the test still gets a realistic value.

## 17. Tell a slash command what never to print

A command that runs a security tool should say so in its own instructions: "never print the full key", "ask before rewriting history".
Claude follows the command file, so the safety rule travels with the plugin instead of depending on the user's prompt.

## 18. Run `claude plugin validate` before you share a plugin

`claude plugin validate .` checks the manifests, and `--profile directory` adds the checks the plugin directory runs: a README of at least 40 words, an icon, a marketplace description. It takes seconds and catches what users would trip over first.

## 19. Point plugin commands at `${CLAUDE_PLUGIN_ROOT}`

A slash command that runs a script shouldn't hard-code `~/.claude/my-script.py`: once it's installed as a plugin, the script lives in the plugin's own folder. Write `python "${CLAUDE_PLUGIN_ROOT}/my-script.py"` in the command file, and it works wherever the plugin gets installed.

## 20. Look at a screenshot, not only at the numbers

I had Claude test a BMI page by reading the results from the DOM. Every number was right, and the page was still broken: the gauge needle was floating away from its centre. A headless screenshot (`chrome --headless=new --screenshot=out.png page.html`) showed it at once. For anything visual, ask for both checks.

## 21. Give it a fake database to test with

A web app I was fixing saves straight to a live database that my friends use. Before letting Claude test anything, I had it replace `window.fetch` in a copy of the page with a function that returns made-up players and records every write. It could then add, vote, delete and even test "the server says no", and the real data was never touched. Say it plainly in the prompt: "test on a copy with a fake fetch, never call the real URL".

## 22. Break the check, then see if the test notices

A passing test proves little if it would pass anyway. After Claude writes a test for something important, ask: "weaken the check in a copy and run the test again". I did this with a file name check, and the test failed on exactly the case I'd weakened. That's the result you want. If the test still passes, it isn't testing anything.

## 23. Make it prove a number before you publish it

"6 of 18 apps have a serious problem" looked great for my README. Before using it I asked for each of the six to be opened and checked.
Three were only demo logins or weak test keys. The honest number was 3.

```
Before I publish this number: open every case behind it, and tell me which ones don't really count.
```

A summary counts matches. It doesn't know if a match matters until something reads it.

## 24. Compare old and new on a real project

After changing a checker, a parser or anything that reads other people's files, unit tests aren't enough. Ask for this too:

```
Run the version from git HEAD and the new version on two big open source projects.
Show me only the lines that differ, and explain each one.
```

I taught a tool to find one more way of reading settings. All tests passed. The comparison showed a new false alarm that every Django project would have had.

## 25. Have both CLAUDE.md and AGENTS.md? Link them

Newer Claude Code versions read `AGENTS.md`, but by default only when there's no `CLAUDE.md`. Add a `CLAUDE.md` and Claude stops reading the other one, without telling you.

Put this line in `CLAUDE.md`:

```
@AGENTS.md
```

Now both are loaded, and you can add Claude-only rules below it. Don't put backticks around the line, or it's just text. A `CLAUDE.local.md` counts as a `CLAUDE.md` here too.

[Docs](https://code.claude.com/docs/en/memory#agents-md)

## 26. A new test has to fail first

I asked for a fix and a test together. Both arrived, everything was green, and the test was useless: it used a file the old code could already handle. I only noticed because I ran the test before the fix went in, and it passed.

```
Write the test first and run it. Show me it failing for the right reason, then write the fix.
```

If the fix is already there, take it out for a minute and run the test again. Read the error too: "failed" because of a typo in the test doesn't count. This is [tip 22](#22-break-the-check-then-see-if-the-test-notices) for bugs instead of checks.

## 27. Before a big delete, ask for the list

"Delete the duplicates" sounds clear until you see what counts as a duplicate. So I split it into two messages:

```
Find what you would delete. Show me the folders, how many files and how many GB. Don't delete anything yet.
```

Then I read the list, and only then say yes, naming the folder. Two things worth asking for:

- **A log file.** Every path and size it removes, saved somewhere you'll find it.
- **Whether it can be undone.** A folder bigger than your Recycle Bin is just gone, and `rm` never uses the bin at all.

## 28. Don't come back to a huge chat after a break

I looked through a week of my own logs to see which messages used the most. Four of the top eight had the same cause, and it wasn't a hard task. I had come back to a long chat hours later.

Claude keeps a saved copy of your chat for a short time, up to an hour, and reading from that copy is cheap. After a longer break it's gone, so your next message sends the whole chat again at a much higher price. Even if that message is just "ok, next".

- **New topic?** Use `/clear` or open a new session.
- **Same topic?** Run `/compact` before you leave, while the copy is still there. You come back to a short summary.

[Docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

## 29. Try your parser on 100 real files

When Claude writes code that reads a file format, it also writes the test files. Those only have the cases it already thought of, so they pass.

Today I needed a small checker that reads GitHub workflow files without a YAML library. The tests passed, so I asked for one more thing:

```
Download about 100 real workflow files from popular repos. Read them with your code
and with a real YAML library, and show me every file where the answers differ.
```

96 of 98 matched. The other two used a YAML feature I hadn't thought about, where one step is written once and used twice. That was fine for my checker, but now I know the limit and could write it down.

The real library is only for the check. Your code doesn't have to depend on it.
