# Claude Mind Map - Fix Plan (Prioritized Task List)

## Phase 1: Plugin Foundation (Priority: CRITICAL)

### 1.1 Plugin Structure Setup
- [ ] Create plugin manifest (.claude-plugin/plugin.json)
- [ ] Set up directory structure (commands/, agents/, skills/, hooks/, scripts/)
- [ ] Create package.json with workspace configuration
- [ ] Add .gitignore for node_modules, dist, etc.
- [ ] Create README.md with installation instructions

### 1.2 Core Commands
- [ ] `/mindmap:plan` - Start planning session command
- [ ] `/mindmap:visualize` - Open visualization window command
- [ ] `/mindmap:add` - Add node manually command
- [ ] `/mindmap:sync` - Force sync command
- [ ] Test all commands load correctly in Claude Code

### 1.3 Planner Agent
- [ ] Create agents/planner.md with system prompt
- [ ] Define conversation flow methodology
- [ ] Specify tool usage patterns (createNode, updateNode, etc.)
- [ ] Add examples for different planning scenarios
- [ ] Test agent activation via `/mindmap:plan`

### 1.4 Planning Skill
- [ ] Create skills/mind-map-planning/SKILL.md
- [ ] Document node type definitions
- [ ] Document relationship types
- [ ] Add planning methodology patterns
- [ ] Include documentation templates

### 1.5 Hooks Configuration
- [ ] Create hooks/hooks.json
- [ ] Configure PostToolUse hook for file sync
- [ ] Configure SessionStart hook for context loading
- [ ] Create scripts/sync-mindmap.sh
- [ ] Create scripts/load-plan-context.sh
- [ ] Test hooks trigger correctly

---

## Phase 2: MCP Server (Priority: HIGH)

### 2.1 MCP Server Scaffolding
- [ ] Initialize mcp-server/ with TypeScript
- [ ] Set up tsconfig.json with strict mode
- [ ] Add @modelcontextprotocol/sdk dependency
- [ ] Create src/index.ts entry point
- [ ] Configure build scripts in package.json

### 2.2 Node Management Tools
- [ ] Implement `mindmap:createNode` tool
- [ ] Implement `mindmap:updateNode` tool
- [ ] Implement `mindmap:deleteNode` tool
- [ ] Implement `mindmap:getNode` tool
- [ ] Implement `mindmap:listNodes` tool
- [ ] Add input validation for all tools
- [ ] Write unit tests for node tools

### 2.3 Edge Management Tools
- [ ] Implement `mindmap:createEdge` tool
- [ ] Implement `mindmap:deleteEdge` tool
- [ ] Add edge type validation (hierarchy, dependency, reference)
- [ ] Write unit tests for edge tools

### 2.4 Visualization Control Tools
- [ ] Implement `mindmap:focusNode` tool
- [ ] Implement `mindmap:zoomToFit` tool
- [ ] Implement `mindmap:highlightPath` tool
- [ ] Write unit tests for visualization tools

### 2.5 File Sync Service
- [ ] Create src/bridge/file-sync.ts
- [ ] Implement loadAllNodes() function
- [ ] Implement saveNode() function
- [ ] Implement createNode() with .md generation
- [ ] Implement updateNode() with frontmatter update
- [ ] Implement deleteNode() with file cleanup
- [ ] Add gray-matter for frontmatter parsing
- [ ] Write unit tests for file sync

### 2.6 WebSocket Bridge
- [ ] Create src/bridge/websocket.ts
- [ ] Implement WebSocket server (port 3847)
- [ ] Add broadcast() for state updates
- [ ] Handle incoming messages from visualization
- [ ] Implement connection management
- [ ] Write integration tests

### 2.7 MCP Configuration
- [ ] Create .mcp.json configuration file
- [ ] Set environment variables (port, data dir)
- [ ] Test MCP server starts correctly
- [ ] Test tools accessible from Claude Code

---

## Phase 3: Visualization App (Priority: HIGH)

### 3.1 React App Scaffolding
- [ ] Initialize app/ with Vite + React + TypeScript
- [ ] Install @xyflow/react (React Flow)
- [ ] Install zustand for state management
- [ ] Set up ESLint + Prettier
- [ ] Configure Tailwind CSS

### 3.2 Zustand Store
- [ ] Create src/store/index.ts
- [ ] Implement nodes state slice
- [ ] Implement edges state slice
- [ ] Implement UI state slice (selectedNode, zoom, etc.)
- [ ] Add CRUD actions for nodes
- [ ] Add CRUD actions for edges
- [ ] Write unit tests for store

### 3.3 Custom Node Components
- [ ] Create src/components/nodes/ProjectNode.tsx
- [ ] Create src/components/nodes/FeatureNode.tsx
- [ ] Create src/components/nodes/TaskNode.tsx
- [ ] Create src/components/nodes/QuestionNode.tsx
- [ ] Create src/components/nodes/DependencyNode.tsx
- [ ] Create src/components/nodes/DocumentNode.tsx
- [ ] Add styling for each node type
- [ ] Export nodeTypes registry

### 3.4 Custom Edge Components
- [ ] Create src/components/edges/HierarchyEdge.tsx
- [ ] Create src/components/edges/DependencyEdge.tsx
- [ ] Create src/components/edges/ReferenceEdge.tsx
- [ ] Export edgeTypes registry

### 3.5 Main Mind Map Component
- [ ] Create src/components/MindMap.tsx
- [ ] Integrate React Flow with custom nodes/edges
- [ ] Add Background, Controls, MiniMap components
- [ ] Implement node drag handling
- [ ] Implement edge connection handling
- [ ] Implement node selection handling
- [ ] Add keyboard shortcuts

### 3.6 Panel Components
- [ ] Create src/components/panels/Toolbar.tsx
- [ ] Create src/components/panels/NodeDetails.tsx
- [ ] Add node editing capabilities
- [ ] Add status/priority selectors

### 3.7 WebSocket Integration
- [ ] Create src/hooks/useWebSocket.ts
- [ ] Connect to MCP server WebSocket
- [ ] Handle incoming state updates
- [ ] Send user actions to server
- [ ] Implement reconnection logic

### 3.8 Styling
- [ ] Create base styles (src/styles/index.css)
- [ ] Create node styles (src/styles/nodes.css)
- [ ] Create edge styles (src/styles/edges.css)
- [ ] Implement dark/light theme toggle
- [ ] Ensure responsive layout

---

## Phase 4: Integration & Testing (Priority: HIGH)

### 4.1 End-to-End Integration
- [ ] Test `/mindmap:plan` creates root node
- [ ] Test planner agent creates nodes during conversation
- [ ] Test nodes appear in visualization in real-time
- [ ] Test moving nodes updates .md files
- [ ] Test external .md edits sync to visualization
- [ ] Test edge creation via agent
- [ ] Test edge creation via UI drag

### 4.2 Plugin Installation Testing
- [ ] Test plugin installs via `claude --plugin-dir`
- [ ] Test commands register correctly
- [ ] Test MCP server starts automatically
- [ ] Test hooks fire on tool use

### 4.3 Error Handling
- [ ] Handle MCP server not running
- [ ] Handle WebSocket disconnection
- [ ] Handle invalid .md file format
- [ ] Handle file system permission errors
- [ ] Add user-friendly error messages

### 4.4 Documentation
- [ ] Write installation guide
- [ ] Write usage guide with examples
- [ ] Document all commands
- [ ] Document node types and relationships
- [ ] Create troubleshooting guide

---

## Phase 5: Polish & Export (Priority: MEDIUM)

### 5.1 Export Functionality
- [ ] Implement `/mindmap:export` command
- [ ] Add PNG export (html2canvas or similar)
- [ ] Add JSON export (React Flow format)
- [ ] Add Markdown export (combined document)
- [ ] Add file selection dialog

### 5.2 UX Improvements
- [ ] Add node search/filter
- [ ] Add auto-layout button (tree, force, radial)
- [ ] Add undo/redo functionality
- [ ] Add loading states
- [ ] Add empty state guidance

### 5.3 Performance
- [ ] Test with 100+ nodes
- [ ] Implement node virtualization if needed
- [ ] Optimize file sync debouncing
- [ ] Profile and fix memory leaks

---

## Phase 6: Distribution (Priority: LOW)

### 6.1 Packaging
- [ ] Create build script for plugin distribution
- [ ] Bundle MCP server for distribution
- [ ] Bundle visualization app
- [ ] Create marketplace.json if needed

### 6.2 Publishing
- [ ] Write CHANGELOG.md
- [ ] Tag version 1.0.0
- [ ] Publish to plugin marketplace
- [ ] Create demo video

---

## Current Focus

**Active Phase:** Phase 1 - Plugin Foundation
**Next Up:** Phase 2.1 - MCP Server Scaffolding

## Progress Tracking

| Phase | Status | Completion |
|-------|--------|------------|
| Phase 1: Plugin Foundation | 🟡 In Progress | 0% |
| Phase 2: MCP Server | ⚪ Not Started | 0% |
| Phase 3: Visualization App | ⚪ Not Started | 0% |
| Phase 4: Integration & Testing | ⚪ Not Started | 0% |
| Phase 5: Polish & Export | ⚪ Not Started | 0% |
| Phase 6: Distribution | ⚪ Not Started | 0% |

---

## Notes

- Focus on vertical slice first: plan command → root node → visualization → sync
- Keep visualization web-based (no Electron) for simplicity
- Use React Flow's built-in features before custom implementations
- Test with Claude Code frequently during development
