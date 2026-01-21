# Claude Mind Map - Technical Requirements

## 1. System Overview

### 1.1 Purpose
Create a Claude Code plugin that provides visual mind map planning capabilities, enabling users to see their project plans develop in real-time while Claude guides them through structured planning conversations.

### 1.2 Key Components
1. **Plugin Layer** - Claude Code commands, agents, skills, and hooks
2. **MCP Server** - Bridge between Claude and visualization
3. **Visualization App** - React Flow-based mind map interface
4. **File Sync** - Bidirectional sync between .md files and graph state

---

## 2. Plugin Requirements

### 2.1 Commands

#### `/mindmap:plan [name]`
- **Purpose:** Start interactive planning session
- **Behavior:**
  1. Check for existing plan in `.claude/mindmap/`
  2. If exists, prompt to continue or start fresh
  3. Create root project node
  4. Activate planner agent
  5. Open visualization (if available)
- **Options:**
  - `--continue` - Resume existing plan
  - `--fresh` - Start new plan
  - `--no-viz` - Skip visualization

#### `/mindmap:visualize`
- **Purpose:** Open mind map visualization
- **Behavior:**
  1. Check if MCP server is running
  2. Launch visualization app or focus existing window
  3. Load current plan state
- **Options:**
  - `--web` - Open in browser
  - `--dark` / `--light` - Theme override

#### `/mindmap:add <label>`
- **Purpose:** Add node manually
- **Options:**
  - `--type` - Node type (project, feature, task, question, dependency, document)
  - `--parent` - Parent node ID or label
  - `--status` - Initial status
  - `--priority` - Priority level
  - `--description` - Node description

#### `/mindmap:connect <source> <target>`
- **Purpose:** Create edge between nodes
- **Options:**
  - `--type` - Edge type (hierarchy, dependency, reference, sequence)

#### `/mindmap:sync`
- **Purpose:** Force synchronization
- **Options:**
  - `--from-files` - Files as source of truth
  - `--from-visual` - Visualization as source of truth
  - `--check` - Dry run

#### `/mindmap:export`
- **Purpose:** Export plan
- **Options:**
  - `--format` - Output format (png, svg, json, markdown, html)
  - `--output` - Output file path

### 2.2 Agent: Planner

**Name:** `mindmap-planner`

**Capabilities:**
- Guided question-based planning
- Node creation during conversation
- Relationship establishment
- Gap detection and suggestions

**Tools Required:**
- `mindmap:createNode`
- `mindmap:updateNode`
- `mindmap:deleteNode`
- `mindmap:createEdge`
- `mindmap:deleteEdge`
- `mindmap:focusNode`
- `AskUserQuestionsTool`

**Conversation Flow:**
1. Project Definition (purpose, users, constraints)
2. Feature Discovery (capabilities, priorities, dependencies)
3. Feature Deep Dive (requirements, tasks, questions)
4. Review & Organize (validate, reorganize, finalize)

### 2.3 Skill: Mind Map Planning

**Content:**
- Node type definitions with use cases
- Relationship type definitions
- Planning methodology patterns
- Documentation templates

### 2.4 Hooks

**PostToolUse (Write|Edit|MultiEdit):**
- Trigger file sync when mindmap files modified
- Notify visualization of changes

**SessionStart:**
- Load existing plan context
- Display plan summary if exists

---

## 3. MCP Server Requirements

### 3.1 Tools

#### Node Management

**mindmap:createNode**
```typescript
Input: {
  type: 'project' | 'feature' | 'task' | 'question' | 'dependency' | 'document',
  label: string,
  parentId?: string,
  description?: string,
  position?: { x: number, y: number },
  status?: 'planning' | 'in-progress' | 'complete' | 'blocked',
  priority?: 'low' | 'medium' | 'high' | 'critical',
  tags?: string[]
}
Output: {
  success: boolean,
  node: NodeObject,
  filePath: string
}
```

**mindmap:updateNode**
```typescript
Input: {
  id: string,
  updates: Partial<NodeData>
}
Output: {
  success: boolean,
  node: NodeObject
}
```

**mindmap:deleteNode**
```typescript
Input: {
  id: string,
  deleteChildren?: boolean
}
Output: {
  success: boolean,
  deletedIds: string[]
}
```

**mindmap:getNode**
```typescript
Input: { id: string }
Output: { node: NodeObject | null }
```

**mindmap:listNodes**
```typescript
Input: {
  type?: string,
  parentId?: string,
  status?: string
}
Output: { nodes: NodeObject[] }
```

#### Edge Management

**mindmap:createEdge**
```typescript
Input: {
  source: string,
  target: string,
  type?: 'hierarchy' | 'dependency' | 'reference' | 'sequence',
  label?: string
}
Output: {
  success: boolean,
  edge: EdgeObject
}
```

**mindmap:deleteEdge**
```typescript
Input: { id: string }
Output: { success: boolean }
```

#### Visualization Control

**mindmap:focusNode**
```typescript
Input: {
  id: string,
  zoom?: number,
  highlight?: boolean
}
Output: { success: boolean }
```

**mindmap:zoomToFit**
```typescript
Input: { padding?: number }
Output: { success: boolean }
```

**mindmap:highlightPath**
```typescript
Input: {
  nodeIds: string[],
  duration?: number
}
Output: { success: boolean }
```

### 3.2 WebSocket Protocol

**Port:** 3847 (configurable)

**Server → Client Messages:**
```typescript
// State update (full)
{ type: 'state:full', payload: { nodes: Node[], edges: Edge[] } }

// Node created
{ type: 'node:created', payload: Node }

// Node updated
{ type: 'node:updated', payload: { id: string, updates: Partial<Node> } }

// Node deleted
{ type: 'node:deleted', payload: { id: string } }

// Edge created
{ type: 'edge:created', payload: Edge }

// Edge deleted
{ type: 'edge:deleted', payload: { id: string } }

// Focus command
{ type: 'view:focus', payload: { nodeId: string, zoom?: number } }
```

**Client → Server Messages:**
```typescript
// Node moved by user
{ type: 'node:moved', payload: { id: string, position: { x: number, y: number } } }

// Node selected
{ type: 'node:selected', payload: { id: string | null } }

// Edge created via drag
{ type: 'edge:created', payload: { source: string, target: string } }

// Request full state
{ type: 'state:request' }
```

### 3.3 File Sync

**Data Directory:** `.claude/mindmap/` (or `$MINDMAP_DATA_DIR`)

**Files:**
```
.claude/mindmap/
├── plan.json           # Master state (React Flow format)
└── nodes/
    ├── <uuid>.md       # Individual node files
    └── ...
```

**Node File Format (Markdown with Frontmatter):**
```markdown
---
id: uuid-string
type: feature
label: User Authentication
parentId: project-root-uuid
childIds:
  - login-uuid
  - registration-uuid
status: planning
priority: high
tags:
  - security
  - user-facing
position:
  x: 250
  y: 100
createdAt: 2025-01-21T10:30:00Z
updatedAt: 2025-01-21T14:45:00Z
conversationContext:
  - question: "What auth methods?"
    answer: "Email and OAuth"
    timestamp: 2025-01-21T10:32:00Z
---

# User Authentication

## Overview
Implement secure user authentication.

## Requirements
- [ ] Email/password login
- [ ] OAuth integration

## Notes
Planning notes here.
```

**Sync Behavior:**
1. **On Node Create:** Generate .md file, update plan.json
2. **On Node Update:** Update .md frontmatter and content
3. **On Node Delete:** Remove .md file, update plan.json
4. **On External Edit:** Parse .md, update state, notify clients
5. **On Position Change:** Update .md frontmatter position field

---

## 4. Visualization App Requirements

### 4.1 Technology Stack
- React 18+
- TypeScript (strict mode)
- @xyflow/react (React Flow v12)
- Zustand for state management
- Tailwind CSS for styling
- Vite for build

### 4.2 Node Types

| Type | Icon | Color | Use Case |
|------|------|-------|----------|
| project | 🎯 | Blue | Root project node |
| feature | 📦 | Green | Major capability |
| task | ✅ | Gray | Specific work item |
| question | ❓ | Yellow | Open decision |
| dependency | 🔗 | Purple | External requirement |
| document | 📄 | Orange | Reference material |

### 4.3 Edge Types

| Type | Style | Marker | Use Case |
|------|-------|--------|----------|
| hierarchy | Solid | Arrow | Parent-child |
| dependency | Dashed | Arrow | Depends on |
| reference | Dotted | None | Related to |
| sequence | Solid | Numbered | Order/flow |

### 4.4 UI Components

**Main View:**
- React Flow canvas (full viewport)
- Background (dots pattern)
- Controls (zoom, fit, lock)
- MiniMap (bottom-right)

**Panels:**
- Toolbar (top-left): Add node, layout, export
- Node Details (top-right): Edit selected node

**Interactions:**
- Drag nodes to reposition
- Connect nodes via handle drag
- Click to select
- Double-click to edit inline
- Right-click for context menu

### 4.5 Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Cmd/Ctrl + F` | Search nodes |
| `Cmd/Ctrl + E` | Export menu |
| `Cmd/Ctrl + L` | Auto-layout |
| `Space` | Fit view |
| `Delete` | Delete selected |
| `Escape` | Deselect all |
| `Cmd/Ctrl + Z` | Undo |
| `Cmd/Ctrl + Shift + Z` | Redo |

### 4.6 State Management (Zustand)

```typescript
interface MindMapState {
  // Data
  nodes: Node[];
  edges: Edge[];
  selectedNodeId: string | null;
  
  // WebSocket
  connected: boolean;
  
  // UI
  theme: 'light' | 'dark';
  
  // Actions
  addNode: (node: Partial<Node>) => string;
  updateNode: (id: string, updates: Partial<NodeData>) => void;
  deleteNode: (id: string, deleteChildren?: boolean) => void;
  addEdge: (edge: Partial<Edge>) => void;
  deleteEdge: (id: string) => void;
  setSelectedNode: (id: string | null) => void;
  loadState: (state: { nodes: Node[]; edges: Edge[] }) => void;
  clearState: () => void;
  
  // React Flow handlers
  onNodesChange: OnNodesChange;
  onEdgesChange: OnEdgesChange;
  onConnect: OnConnect;
}
```

---

## 5. Non-Functional Requirements

### 5.1 Performance
- Support 500+ nodes without lag
- File sync within 500ms
- WebSocket latency < 100ms

### 5.2 Reliability
- Graceful degradation when visualization unavailable
- Auto-reconnect WebSocket
- Data persistence in .md files (no data loss)

### 5.3 Usability
- Intuitive drag-and-drop
- Clear visual hierarchy
- Responsive to window resize
- Accessible (keyboard navigation)

### 5.4 Security
- No external network calls (local only)
- File operations restricted to project directory

---

## 6. Testing Requirements

### 6.1 Unit Tests
- MCP tool handlers (node CRUD, edge CRUD)
- File sync operations
- Zustand store actions
- Markdown parsing/generation

### 6.2 Integration Tests
- MCP server ↔ Claude Code
- WebSocket communication
- File watcher → state updates

### 6.3 E2E Tests
- Planning session flow
- Node manipulation via UI
- Export functionality
