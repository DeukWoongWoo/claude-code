# Claude Code Configuration

My personal Claude Code configuration with agents, commands, skills, and hooks. Feel free to use as reference or inspiration.

## Directory Structure

```
.claude/
├── settings.local.json    # Local environment settings
├── agents/                # Specialized sub-agents
├── commands/              # Workflow commands
└── skills/                # Modular capability packages
```

## Agents

Specialized sub-agents that execute specific roles within workflows.

| Agent | Description | Tools |
|-------|-------------|-------|
| code-reviewer | Reviews code changes with Codex validation and iteration (max 3 rounds) | Read, Grep, Glob, Bash |
| claude-query | Gets Claude Opus perspective on a question | Read, Grep, Glob, WebSearch |
| codex-query | Queries OpenAI Codex via `codex exec` CLI | Bash |
| gemini-query | Queries Google Gemini via `gemini` CLI | Bash |

## Commands

Workflow commands that orchestrate agent execution.

| Command | Description |
|---------|-------------|
| `/code-review` | Orchestrates code review workflow using code-reviewer agent |

## Skills

Modular packages that extend Claude's capabilities. See each skill's README.md for detailed usage.

| Skill | Description | README |
|-------|-------------|--------|
| claude-md-validator | Validates and improves CLAUDE.md files | [README](.claude/skills/claude-md-validator/README.md) |
| llm-council | Multi-LLM opinion aggregator (Claude, Gemini, Codex) | [README](.claude/skills/llm-council/README.md) |
| commit-organizer | Organizes git changes into logical commits | [README](.claude/skills/commit-organizer/README.md) |
| systematic-solver | Systematic problem-solving with ARIA workflow | [README](.claude/skills/systematic-solver/README.md) |

## Prerequisites

Some agents and skills require external CLI tools.

### Gemini CLI

```bash
# npm (requires Node.js 20+)
npm install -g @google/gemini-cli

# or Homebrew
brew install gemini-cli
```

For more details: [gemini-cli GitHub](https://github.com/google-gemini/gemini-cli)

### Codex CLI

```bash
# npm
npm install -g @openai/codex

# or Homebrew
brew install --cask codex
```

For more details: [Codex CLI Documentation](https://developers.openai.com/codex/cli)

### Environment Variables

| Variable | Description | Required For |
|----------|-------------|--------------|
| `OPENAI_API_KEY` | OpenAI API key | codex-query, llm-council |
| `GOOGLE_API_KEY` | Google API key | gemini-query, llm-council |

## License

MIT License - see [LICENSE](LICENSE) for details.

## Disclaimer

This is an unofficial, community project and is not affiliated with Anthropic, Google, or OpenAI.
