# Claude Mind Map Plugin - Development Instructions

## Project Overview

Build a Claude Code plugin that transforms the planning process into an interactive, visual mind map experience. The plugin enables visual learners to see their project plans take shape in real-time while Claude helps build comprehensive documentation through guided conversation.

## Core Value Proposition

1. **See the Plan** - Visualize project structure as it develops using React Flow
2. **Build Documentation** - Auto-generate .md files for each node with frontmatter
3. **Interactive Planning** - Use AskUserQuestionsTool to refine ideas through conversation
4. **Connected Thinking** - Show relationships between components, features, and tasks

## Target Users

- Visual learners who struggle with text-heavy planning
- Product owners and project managers using Claude Code
- Creative professionals who think in diagrams rather than lists
- Teams who want to see the "big picture" of their projects

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Claude Mind Map Plugin                        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────────────┐ │
│  │   Claude     │────▶│   Plugin     │────▶│   React Flow         │ │
│  │   Code       │◀────│   Bridge     │◀────│   Visualization      │ │
│  │   Terminal   │     │   (MCP+Hooks)│     │   (Web App)          │ │
│  └──────────────┘     └──────────────┘     └──────────────────────┘ │
│         │                    │                       │               │
│         ▼                    ▼                       ▼               │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────────────┐ │
│  │   Planning   │     │   .md File   │     │   Node State         │ │
│  │   Commands   │     │   Generator  │     │   Manager            │ │
│  └──────────────┘     └──────────────┘     └──────────────────────┘ │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Development Guidelines

### Technology Stack

**Plugin Layer:**
- Claude Code Plugin System (commands, agents, skills, hooks, MCP)
- Shell scripts for hooks and sync operations
- TypeScript for MCP server

**Visualization Layer:**
- React 18+ with TypeScript
- React Flow (@xyflow/react) for node-based visualization
- Zustand for state management
- Vite for development/build
- WebSocket for real-time communication

**Documentation Layer:**
- Markdown with YAML frontmatter (gray-matter)
- File system watcher (chokidar)
- JSON for graph state persistence

### Code Quality Standards

1. **TypeScript Strict Mode** - All TypeScript must use strict mode
2. **ESLint + Prettier** - Consistent code formatting
3. **Component Tests** - React components should have tests
4. **Integration Tests** - Test MCP tools and file sync
5. **Error Handling** - Graceful degradation when visualization unavailable

### File Structure Convention

```
claude-mindmap/
├── .claude-plugin/
│   └── plugin.json              # Plugin manifest
├── commands/                    # Slash commands (markdown)
├── agents/                      # Agent definitions (markdown)
├── skills/                      # Claude skills (markdown)
├── hooks/
│   └── hooks.json              # Event hooks config
├── scripts/                     # Shell scripts for hooks
├── mcp-server/                  # MCP server (TypeScript)
│   ├── src/
│   │   ├── index.ts
│   │   ├── tools/
│   │   └── bridge/
│   └── package.json
├── app/                         # Visualization app (React)
│   ├── src/
│   │   ├── components/
│   │   ├── store/
│   │   ├── hooks/
│   │   └── utils/
│   └── package.json
└── docs/                        # Documentation
```

---

## Implementation Constraints

### Must Have (MVP)
- [ ] `/mindmap:plan` command to start planning sessions
- [ ] Planner agent with guided question flow
- [ ] React Flow visualization with custom node types
- [ ] MCP server for Claude ↔ Visualization communication
- [ ] .md file generation with frontmatter for each node
- [ ] Real-time sync between visualization and files
- [ ] Basic node types: project, feature, task, question

### Should Have
- [ ] `/mindmap:export` to PNG/JSON/Markdown
- [ ] Node status management (planning, in-progress, complete)
- [ ] Keyboard shortcuts in visualization
- [ ] Mini-map navigation
- [ ] Dark/light theme support

### Could Have (Post-MVP)
- [ ] Multiple plan support
- [ ] Collaboration features
- [ ] Plan templates
- [ ] AI-powered suggestions
- [ ] Integration with Jira/Linear

### Won't Have (Out of Scope)
- Mobile app
- Electron desktop wrapper (use web for now)
- Real-time collaboration
- Version control for plans

---

## Testing Requirements

### Unit Tests
- MCP tool handlers
- File sync service
- Markdown parsing/generation
- Zustand store actions

### Integration Tests
- Plugin command execution
- MCP ↔ WebSocket communication
- File watcher → UI updates
- End-to-end planning flow

### Manual Testing Checklist
- [ ] Start planning session creates root node
- [ ] Adding nodes updates visualization in real-time
- [ ] Moving nodes in UI updates .md file positions
- [ ] External .md edits sync to visualization
- [ ] Export produces valid files

---

## Exit Conditions

Signal completion with `EXIT_SIGNAL: true` in RALPH_STATUS when:

1. All tasks in current phase are complete AND tested
2. Documentation is updated
3. No known bugs or regressions

Continue with `EXIT_SIGNAL: false` when:
- Tasks remain in current phase
- Tests are failing
- Documentation needs updates
- Moving to next phase

---

## RALPH_STATUS Block Format

At the end of each response, include:

```
RALPH_STATUS:
  PHASE: [current phase number]
  STATUS: [WORKING|COMPLETE|BLOCKED]
  EXIT_SIGNAL: [true|false]
  COMPLETED:
    - [completed item 1]
    - [completed item 2]
  NEXT:
    - [next task 1]
    - [next task 2]
  BLOCKERS: [none|description of blockers]
```

---

## Build & Run Instructions

### Development Setup

```bash
# Install plugin dependencies
npm install

# Install MCP server
cd mcp-server && npm install && npm run build && cd ..

# Install visualization app
cd app && npm install && cd ..

# Start development
npm run dev  # Runs both MCP server and app in watch mode
```

### Testing Plugin in Claude Code

```bash
# Install plugin locally for testing
claude --plugin-dir ./

# Test commands
/mindmap:plan "Test Project"
/mindmap:visualize
```

### Building for Distribution

```bash
npm run build  # Builds MCP server and app
npm run package  # Creates distributable plugin
```
