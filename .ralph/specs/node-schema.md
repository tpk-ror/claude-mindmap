# Claude Mind Map - Node & Edge Schema

## Node Schema

### Core Node Structure

```typescript
interface MindMapNode {
  // ===== Identity =====
  id: string;                    // UUID v4
  type: NodeType;                // Determines rendering and behavior
  
  // ===== Display =====
  label: string;                 // Short display name (required)
  description?: string;          // Longer description (optional)
  icon?: string;                 // Emoji or icon identifier
  
  // ===== Position (React Flow) =====
  position: {
    x: number;
    y: number;
  };
  
  // ===== Hierarchy =====
  parentId?: string;             // Parent node ID (null for root)
  childIds: string[];            // Direct children IDs
  
  // ===== Status =====
  status: NodeStatus;
  priority?: Priority;
  
  // ===== Metadata =====
  tags: string[];
  assignee?: string;
  
  // ===== Documentation =====
  mdFilePath: string;            // Path to .md file
  content: {
    overview?: string;           // Markdown content
    requirements?: string[];     // Checklist items
    notes?: string;              // Free-form notes
    questions?: string[];        // Pending questions
  };
  
  // ===== Timestamps =====
  createdAt: string;             // ISO 8601
  updatedAt: string;             // ISO 8601
  
  // ===== Conversation Context =====
  conversationContext?: ConversationEntry[];
}

type NodeType = 
  | 'project'     // Root node - one per plan
  | 'feature'     // Major capability or epic
  | 'task'        // Specific work item
  | 'question'    // Open decision or unknown
  | 'dependency'  // External requirement
  | 'document';   // Reference material

type NodeStatus = 
  | 'planning'      // Being defined
  | 'in-progress'   // Work started
  | 'complete'      // Done
  | 'blocked';      // Waiting on something

type Priority = 
  | 'low'
  | 'medium'
  | 'high'
  | 'critical';

interface ConversationEntry {
  question: string;
  answer: string;
  timestamp: string;             // ISO 8601
}
```

---

## Node Type Definitions

### Project Node
**Purpose:** Root of the plan. Every plan has exactly one.

**Visual:**
- Icon: 🎯
- Color: Blue (#3B82F6)
- Size: Large
- Border: Bold

**Required Fields:**
- `label` - Project name
- `description` - Project purpose

**Optional Fields:**
- `tags` - Technology stack, domain, etc.
- `content.overview` - Full project description
- `content.requirements` - High-level requirements

**Children:** Feature nodes

**Example:**
```yaml
id: proj-123
type: project
label: "Mobile Fitness App"
description: "Fitness tracking app for beginners"
status: planning
tags: [mobile, react-native, health]
```

---

### Feature Node
**Purpose:** Major capability or functional area.

**Visual:**
- Icon: 📦
- Color: Green (#10B981)
- Size: Medium
- Border: Normal

**Required Fields:**
- `label` - Feature name
- `parentId` - Must have parent (project or feature)

**Optional Fields:**
- `description` - Feature description
- `priority` - Feature priority
- `status` - Development status
- `content.requirements` - Feature requirements

**Parents:** Project or Feature (for sub-features)
**Children:** Task, Question, or sub-Feature nodes

**Example:**
```yaml
id: feat-456
type: feature
label: "User Authentication"
parentId: proj-123
description: "Secure login and session management"
status: planning
priority: high
```

---

### Task Node
**Purpose:** Specific, actionable work item.

**Visual:**
- Icon: ✅ (or ⬜ if incomplete)
- Color: Gray (#6B7280)
- Size: Small
- Border: Thin

**Required Fields:**
- `label` - Task description
- `parentId` - Must have parent (feature)

**Optional Fields:**
- `description` - Detailed description
- `status` - Task status
- `priority` - Task priority
- `assignee` - Who's responsible
- `content.requirements` - Acceptance criteria

**Parents:** Feature or Task (for sub-tasks)
**Children:** Sub-task nodes (optional)

**Example:**
```yaml
id: task-789
type: task
label: "Implement login form"
parentId: feat-456
status: in-progress
priority: high
assignee: "developer"
```

---

### Question Node
**Purpose:** Unresolved decision or unknown.

**Visual:**
- Icon: ❓
- Color: Yellow (#F59E0B)
- Size: Small
- Border: Dashed

**Required Fields:**
- `label` - The question
- `parentId` - Node the question relates to

**Optional Fields:**
- `description` - Context for the question
- `content.notes` - Options being considered

**Parents:** Any node
**Children:** None

**Status Meanings:**
- `planning` - Question open
- `in-progress` - Being discussed
- `complete` - Resolved (update label with decision)

**Example:**
```yaml
id: q-101
type: question
label: "Which OAuth providers?"
parentId: feat-456
status: planning
description: "Need to decide which OAuth providers to support"
content:
  notes: |
    Options:
    - Google only (simplest)
    - Google + Apple (covers iOS)
    - Google + Apple + Facebook (broadest)
```

---

### Dependency Node
**Purpose:** External requirement or integration.

**Visual:**
- Icon: 🔗
- Color: Purple (#8B5CF6)
- Size: Small
- Border: Double

**Required Fields:**
- `label` - Dependency name
- `parentId` - Feature that needs it

**Optional Fields:**
- `description` - What it provides
- `status` - Integration status
- `content.notes` - API docs, setup instructions

**Parents:** Feature or Task
**Children:** None

**Example:**
```yaml
id: dep-202
type: dependency
label: "Stripe API"
parentId: feat-payments
status: planning
description: "Payment processing integration"
```

---

### Document Node
**Purpose:** Reference material, specification, or design.

**Visual:**
- Icon: 📄
- Color: Orange (#F97316)
- Size: Small
- Border: Normal

**Required Fields:**
- `label` - Document title
- `parentId` - What it relates to

**Optional Fields:**
- `description` - Document summary
- `content.overview` - Document content or link

**Parents:** Any node
**Children:** None

**Example:**
```yaml
id: doc-303
type: document
label: "API Specification"
parentId: feat-456
description: "OpenAPI spec for auth endpoints"
content:
  overview: "See /docs/api-spec.yaml"
```

---

## Edge Schema

### Core Edge Structure

```typescript
interface MindMapEdge {
  id: string;                    // UUID or "source-target" format
  source: string;                // Source node ID
  target: string;                // Target node ID
  type: EdgeType;                // Determines rendering
  label?: string;                // Optional edge label
  animated?: boolean;            // Animation for emphasis
}

type EdgeType = 
  | 'hierarchy'     // Parent-child (default)
  | 'dependency'    // A depends on B
  | 'reference'     // Related but independent
  | 'sequence';     // Order of execution
```

---

## Edge Type Definitions

### Hierarchy Edge
**Purpose:** Parent-child relationship. Default edge type.

**Visual:**
- Style: Solid line
- Color: Gray (#9CA3AF)
- Marker: Arrow (target end)
- Animated: No

**Usage:**
- Project → Feature
- Feature → Task
- Feature → Sub-feature
- Task → Sub-task

**Example:**
```yaml
id: edge-1
source: proj-123
target: feat-456
type: hierarchy
```

---

### Dependency Edge
**Purpose:** "A depends on B" - B must be done before A.

**Visual:**
- Style: Dashed line
- Color: Red (#EF4444)
- Marker: Arrow (target end)
- Animated: Yes (optional, for emphasis)

**Usage:**
- Feature → Dependency (external)
- Feature → Feature (blocking)
- Task → Task (blocking)

**Example:**
```yaml
id: edge-2
source: feat-payments
target: feat-auth
type: dependency
label: "requires"
```

---

### Reference Edge
**Purpose:** Cross-reference, related but not blocking.

**Visual:**
- Style: Dotted line
- Color: Blue (#3B82F6)
- Marker: None (or small dot)
- Animated: No

**Usage:**
- Feature → Document
- Feature → Feature (related)
- Task → Task (related)

**Example:**
```yaml
id: edge-3
source: feat-auth
target: doc-api-spec
type: reference
```

---

### Sequence Edge
**Purpose:** Order or flow of execution.

**Visual:**
- Style: Solid line
- Color: Green (#10B981)
- Marker: Arrow with number
- Animated: No

**Usage:**
- Task → Task (in order)
- Feature → Feature (phases)

**Example:**
```yaml
id: edge-4
source: task-design
target: task-implement
type: sequence
label: "1"
```

---

## Frontmatter Schema (for .md files)

```yaml
---
# Identity
id: string                       # Required, UUID
type: NodeType                   # Required

# Display
label: string                    # Required
description: string              # Optional

# Hierarchy
parentId: string                 # Optional (null for root)
childIds: string[]               # Auto-managed

# Status
status: NodeStatus               # Required
priority: Priority               # Optional
tags: string[]                   # Optional

# Position
position:
  x: number
  y: number

# Timestamps
createdAt: string                # ISO 8601
updatedAt: string                # ISO 8601

# Conversation Context
conversationContext:
  - question: string
    answer: string
    timestamp: string
---

# {label}

## Overview
{content.overview}

## Requirements
{content.requirements as checklist}

## Notes
{content.notes}

## Related
{wiki-style links to related nodes}
```

---

## Validation Rules

### Node Validation
1. `id` must be unique
2. `type` must be valid NodeType
3. `label` cannot be empty
4. `parentId` must reference existing node (except root)
5. `position.x` and `position.y` must be numbers
6. `status` must be valid NodeStatus
7. `priority` if present must be valid Priority
8. `createdAt` and `updatedAt` must be valid ISO 8601

### Edge Validation
1. `id` must be unique
2. `source` must reference existing node
3. `target` must reference existing node
4. `source` cannot equal `target` (no self-loops)
5. `type` must be valid EdgeType
6. No duplicate edges (same source-target-type)

### Plan Validation
1. Exactly one node with `type: 'project'` and no `parentId`
2. All nodes except root must have valid `parentId`
3. No orphaned nodes (unreachable from root)
4. No circular hierarchy references
