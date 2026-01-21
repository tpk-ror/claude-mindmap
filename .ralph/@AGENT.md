# Claude Mind Map - Agent Instructions

## Project Information

- **Name:** claude-mindmap
- **Type:** Claude Code Plugin
- **Language:** TypeScript, React, Shell
- **Status:** Development

## Directory Structure

```
claude-mindmap/
├── .claude-plugin/
│   └── plugin.json              # Plugin manifest (required)
├── commands/                    # Slash commands
│   ├── plan.md
│   ├── visualize.md
│   ├── add.md
│   ├── connect.md
│   ├── sync.md
│   └── export.md
├── agents/
│   └── planner.md              # Planning conversation agent
├── skills/
│   └── mind-map-planning/
│       └── SKILL.md            # Planning methodology skill
├── hooks/
│   └── hooks.json              # Event hooks configuration
├── scripts/
│   ├── sync-mindmap.sh         # File sync script
│   └── load-plan-context.sh    # Session start script
├── mcp-server/                  # MCP Server (TypeScript)
│   ├── package.json
│   ├── tsconfig.json
│   └── src/
│       ├── index.ts            # Entry point
│       ├── tools/
│       │   ├── nodes.ts        # Node management tools
│       │   ├── edges.ts        # Edge management tools
│       │   └── visualization.ts # UI control tools
│       └── bridge/
│           ├── websocket.ts    # WebSocket server
│           └── file-sync.ts    # File system sync
├── app/                         # Visualization App (React)
│   ├── package.json
│   ├── vite.config.ts
│   ├── tsconfig.json
│   └── src/
│       ├── main.tsx
│       ├── App.tsx
│       ├── components/
│       │   ├── MindMap.tsx
│       │   ├── nodes/          # Custom node components
│       │   ├── edges/          # Custom edge components
│       │   └── panels/         # UI panels
│       ├── store/              # Zustand state
│       ├── hooks/              # Custom React hooks
│       └── styles/             # CSS styles
├── .mcp.json                    # MCP configuration
├── package.json                 # Root workspace config
└── README.md
```

## Build Commands

### Root Level
```bash
# Install all dependencies (root, mcp-server, app)
npm install

# Build everything
npm run build

# Development mode (watches all packages)
npm run dev

# Run tests
npm test

# Lint
npm run lint

# Clean build artifacts
npm run clean
```

### MCP Server
```bash
cd mcp-server

# Install dependencies
npm install

# Build TypeScript
npm run build

# Watch mode
npm run dev

# Run tests
npm test
```

### Visualization App
```bash
cd app

# Install dependencies
npm install

# Development server (port 5173)
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run tests
npm test
```

## Testing in Claude Code

### Install Plugin Locally
```bash
# From project root
claude --plugin-dir ./
```

### Test Commands
```bash
# Start a planning session
/mindmap:plan "My Test Project"

# Open visualization (after MCP server and app are running)
/mindmap:visualize

# Add a node manually
/mindmap:add "Test Feature" --type feature

# Sync files
/mindmap:sync
```

### Manual Testing Checklist
1. Start MCP server: `cd mcp-server && npm run dev`
2. Start app: `cd app && npm run dev`
3. Open app in browser: http://localhost:5173
4. Start Claude Code with plugin: `claude --plugin-dir ./`
5. Run `/mindmap:plan "Test"`
6. Verify root node appears in visualization
7. Interact with planner agent, verify nodes created
8. Move node in visualization, verify .md file updated
9. Edit .md file externally, verify visualization updates

## Environment Variables

### MCP Server
```bash
MINDMAP_PORT=3847              # WebSocket server port
MINDMAP_DATA_DIR=./.claude/mindmap  # Default data directory
```

### Visualization App
```bash
VITE_WS_URL=ws://localhost:3847  # WebSocket URL for MCP connection
```

## Key Files

### Plugin Manifest (.claude-plugin/plugin.json)
Defines plugin metadata and capabilities.

### MCP Configuration (.mcp.json)
Configures MCP server startup for Claude Code.

### Hooks Configuration (hooks/hooks.json)
Defines event hooks for PostToolUse and SessionStart.

### State Files (created at runtime)
```
.claude/mindmap/
├── plan.json           # Master plan state (graph data)
└── nodes/              # Individual node .md files
    ├── <node-id>.md
    └── ...
```

## Dependencies

### MCP Server (mcp-server/package.json)
- @modelcontextprotocol/sdk - MCP SDK
- ws - WebSocket server
- gray-matter - Frontmatter parsing
- chokidar - File watching
- uuid - ID generation

### Visualization App (app/package.json)
- react, react-dom - UI framework
- @xyflow/react - React Flow for visualization
- zustand - State management
- tailwindcss - Styling

## Common Issues

### MCP Server Won't Start
- Check if port 3847 is already in use
- Verify TypeScript compiled successfully
- Check .mcp.json configuration

### Visualization Not Updating
- Verify WebSocket connection in browser console
- Check MCP server logs for errors
- Ensure file sync service is watching correct directory

### Commands Not Registering
- Verify plugin.json is valid JSON
- Check command .md files have correct frontmatter
- Restart Claude Code after plugin changes

### Hooks Not Firing
- Verify hooks.json syntax
- Check script permissions (chmod +x)
- Look for hook errors in Claude Code output

## Code Style

- TypeScript strict mode
- Prettier for formatting
- ESLint for linting
- React functional components with hooks
- Zustand for global state (no Redux)
- CSS modules or Tailwind (no styled-components)

## Git Workflow

- Main branch: `main`
- Feature branches: `feature/<name>`
- Commit messages: Conventional Commits format
- PR required for main branch
