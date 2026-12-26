<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://langspan.dev/assets/brand/langspan-lockup-dark.svg">
  <img alt="LangSpan" src="https://langspan.dev/assets/brand/langspan-lockup-light.svg" width="288" height="80">
</picture>

**Keep your AI coding tools. Get them working together.**

You have two AI coding agents working on one project. One renames a function. The other is still writing code that calls the old name. Both tell you they're done. Then you run it, and it breaks.

LangSpan is a small program on your computer that connects them:

- **You keep your tools.** Stay in Claude Code, Codex, Grok Build and Antigravity. Use one or several.
- **Your agents know about each other.** Each one is told what the others are working on, so it can deal with a clash while it's still working.
- **Finished work goes in by itself, if you want that.** LangSpan tests each piece on top of your newest main branch. If it passes, it's pushed. If it doesn't, the agent gets it back. You're asked before the first push.

<img alt="Two Claude Code sessions, one above the other. The first renames fetch_user to load_user. The second is asked for a page that uses fetch_user, says that another session is renaming it, and uses the new name" src="https://raw.githubusercontent.com/Langspan/LangSpan.dev/main/docs/assets/recordings/two-agents-one-rename.gif" width="760">

*A real recording of two Claude Code sessions in one folder, at double speed.*

Free and open source, for macOS and Linux. No account, no tracking.

**[Get LangSpan](https://github.com/Langspan/LangSpan.dev)** · [langspan.dev](https://langspan.dev/)
