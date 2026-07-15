# Mufal Meetings for Claude Code

Connect Claude Code to the user's Mufal meeting history through OAuth. The plugin exposes six read-only MCP tools for meetings, transcripts, saved meeting chats, projects, dated timelines, decisions, and action items.

Product page: <https://mufal.com/mufal-for-claude-code>

## Install from this repository

```bash
claude plugin marketplace add https://github.com/Fomox-com/mufal-meetings-claude
claude plugin install mufal-meetings@fomox
```

Restart Claude Code or run `/reload-plugins`, then open `/mcp` and authenticate the server named `plugin:mufal-meetings:mufal`.

Claude Code uses a loopback OAuth callback such as `http://localhost:<port>/callback`. Keep the Claude Code session open until the browser returns. If the browser shows `ERR_CONNECTION_REFUSED`, restart authentication from `/mcp`; it means Claude Code's temporary local callback listener was not running anymore.

The skill is available automatically and can also be invoked as `/mufal-meetings:mufal-meeting-context`.

See `MANUAL.md` for the complete French usage guide.
