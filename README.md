# Claude Mind Map

> Visual mind map planning for Claude Code - Transform your planning process into an interactive visualization

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-Plugin-purple.svg)](https://claude.ai/code)

## Overview

Claude Mind Map is a Claude Code plugin that transforms the planning process into an interactive, visual mind map experience. Designed for visual learners and creative thinkers, it lets you see your project plans take shape in real-time while Claude guides you through structured planning conversations.

### Key Features

- **🗺️ Visual Planning** - See your project structure as an interactive mind map
- **💬 Guided Conversation** - Claude asks questions and builds the plan with you
- **📝 Auto-Documentation** - Each node generates a Markdown file with frontmatter
- **🔄 Real-time Sync** - Changes in the visualization update the files and vice versa
- **🎯 Relationship Mapping** - Show dependencies, references, and hierarchy

## Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/claude-mindmap.git
cd claude-mindmap

# Install dependencies
npm install

# Build MCP server
cd mcp-server && npm run build && cd ..

# Install in Claude Code
claude --plugin-dir ./
```

### Usage

```bash
# Start a planning session
/mindmap:plan "My New Project"

# Claude will ask questions and build your plan interactively

# Open the visualization
/mindmap:visualize

# Add nodes manually
/mindmap:add "User Authentication" --type feature

# Export your plan
/mindmap:export --format png
```

## How It Works

```
┌─────────────────────────────────────────────────────────────────────┐
│                              User                                   │
│                                │                                     │
│                    ┌───────────▼───────────┐                        │
│                    │    Claude Code        │                        │
│                    │  /mindmap:plan        │                        │
│                    └───────────┬───────────┘                        │
│                                │                                     │
│         ┌──────────────────────┼──────────────────────┐             │
│         ▼                      ▼                      ▼             │
│  ┌─────────────┐       ┌─────────────┐       ┌─────────────┐        │
│  │   Planner   │       │  MCP Server │       │ Visualization│       │
│  │   Agent     │◀─────▶│   (Bridge)  │◀─────▶│  (React Flow)│       │
│  └─────────────┘       └─────────────┘       └─────────────┘        │
│         │                      │                      │             │
│         └──────────────────────┼──────────────────────┘             │
│                                ▼                                     │
│                    ┌───────────────────────┐                        │
│                    │   .claude/mindmap/    │                        │
│                    │   ├── plan.json       │                        │
│                    │   └── nodes/*.md      │                        │
│                    └───────────────────────┘                        │
└─────────────────────────────────────────────────────────────────────┘
```

1. **You start a planning session** with `/mindmap:plan`
2. **Claude's planner agent** asks guided questions about your project
3. **Nodes are created in real-time** as Claude learns about your project
4. **The visualization** shows your plan taking shape
5. **Markdown files** are generated for each node with full context

## Node Types

| Type | Icon | Purpose |
|------|------|---------|
| Project | 🎯 | Root node - your project |
| Feature | 📦 | Major capability or epic |
| Task | ✅ | Specific work item |
| Question | ❓ | Open decision or unknown |
| Dependency | 🔗 | External requirement |
| Document | 📄 | Reference material |

## Commands

| Command | Description |
|---------|-------------|
| `/mindmap:plan [name]` | Start interactive planning session |
| `/mindmap:visualize` | Open the mind map visualization |
| `/mindmap:add <label>` | Add a node manually |
| `/mindmap:connect <src> <tgt>` | Create relationship between nodes |
| `/mindmap:sync` | Force sync between files and visualization |
| `/mindmap:export` | Export plan to PNG, JSON, or Markdown |

## Project Structure

```
claude-mindmap/
├── .claude-plugin/          # Plugin configuration
├── commands/                # Slash commands
├── agents/                  # Claude agents
├── skills/                  # Claude skills
├── hooks/                   # Event hooks
├── mcp-server/              # MCP server (TypeScript)
├── app/                     # Visualization app (React)
└── .ralph/                  # RALPH development docs
```

## Development

This project uses the [RALPH methodology](https://github.com/frankbria/ralph-claude-code) for autonomous development.

```bash
# View the development plan
cat .ralph/@fix_plan.md

# Run Ralph for autonomous development
ralph --monitor
```

### Prerequisites

- Node.js 18+
- Claude Code CLI
- npm or pnpm

### Development Setup

```bash
# Install all dependencies
npm install

# Start MCP server in watch mode
cd mcp-server && npm run dev

# Start visualization app in dev mode
cd app && npm run dev

# Test plugin in Claude Code
claude --plugin-dir ./
```

## Documentation

- [Project Plan](.ralph/PROMPT.md) - Development instructions
- [Task List](.ralph/@fix_plan.md) - Prioritized tasks
- [Requirements](.ralph/specs/requirements.md) - Technical requirements
- [Node Schema](.ralph/specs/node-schema.md) - Node and edge definitions
- [Implementation Status](.ralph/IMPLEMENTATION_STATUS.md) - Progress tracking

## Contributing

Contributions are welcome! Please read the development documentation in `.ralph/` before contributing.

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests: `npm test`
5. Submit a pull request

## License

MIT License - See [LICENSE](LICENSE) for details.

## Acknowledgments

- [React Flow](https://reactflow.dev/) - The visualization library
- [RALPH](https://github.com/frankbria/ralph-claude-code) - Development methodology
- [Claude Code](https://claude.ai/code) - The AI coding assistant

---

**Ready to visualize your next project?** Start with `/mindmap:plan` and let the planning begin!
