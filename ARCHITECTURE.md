# Architecture Documentation

This document provides a comprehensive overview of the Mermaid Chart VS Code Extension architecture, design decisions, and component interactions.

## Table of Contents

- [System Overview](#system-overview)
- [Architecture Diagram](#architecture-diagram)
- [Core Components](#core-components)
- [Data Flow](#data-flow)
- [Key Design Decisions](#key-design-decisions)
- [Technology Stack](#technology-stack)
- [Extension Lifecycle](#extension-lifecycle)
- [Webview Architecture](#webview-architecture)
- [Cloud Synchronization](#cloud-synchronization)
- [AI Integration](#ai-integration)
- [Security Considerations](#security-considerations)

## System Overview

The Mermaid Chart VS Code Extension is a sophisticated diagramming tool that combines:

1. **Local diagram editing** with real-time preview
2. **Cloud synchronization** with MermaidChart service
3. **AI-powered diagram generation** via GitHub Copilot integration
4. **Rich syntax highlighting** for 25+ diagram types
5. **Export capabilities** to SVG and PNG formats

### Architecture Layers

```
┌─────────────────────────────────────────────────────────┐
│                    VS Code API Layer                     │
│  (Commands, Providers, Authentication, Language Model)   │
└─────────────────────────────────────────────────────────┘
                           │
┌─────────────────────────────────────────────────────────┐
│                  Extension Core Layer                    │
│    (Extension.ts, Panels, Services, Event Handlers)     │
└─────────────────────────────────────────────────────────┘
                           │
├───────────────┬──────────┴──────────┬──────────────────┤
│               │                     │                   │
┌───────────┐ ┌─────────────┐ ┌──────────────┐ ┌────────────┐
│  Webview  │ │   Mermaid   │ │ MermaidChart │ │     AI     │
│    UI     │ │   Renderer  │ │     SDK      │ │ Integration│
│ (Svelte)  │ │ (Mermaid.js)│ │   (Cloud)    │ │  (Copilot) │
└───────────┘ └─────────────┘ └──────────────┘ └────────────┘
```

## Architecture Diagram

```mermaid
graph TB
    subgraph "VS Code Host"
        Extension[Extension Host]
        Webview[Webview Process]
        Editor[Text Editor]
        TreeView[Tree View]
        CodeLens[Code Lens]
        Auth[Auth Provider]
    end

    subgraph "Extension Core"
        ExtensionTS[extension.ts<br/>Entry Point]
        PreviewPanel[Preview Panel]
        LoginPanel[Login Panel]
        MermaidProvider[Mermaid Provider]
        SyncHandler[Sync Handler]
        RenderService[Render Service]
    end

    subgraph "AI Features"
        ChatParticipant[Chat Participant]
        AITools[AI Tools]
        PromptTSX[Prompt TSX]
    end

    subgraph "External Services"
        MermaidChart[MermaidChart API]
        Copilot[GitHub Copilot]
        Mermaid[Mermaid.js Renderer]
    end

    Extension --> ExtensionTS
    ExtensionTS --> PreviewPanel
    ExtensionTS --> LoginPanel
    ExtensionTS --> MermaidProvider
    ExtensionTS --> ChatParticipant

    PreviewPanel --> Webview
    Webview --> Mermaid

    MermaidProvider --> TreeView
    MermaidProvider --> MermaidChart

    ChatParticipant --> Copilot
    ChatParticipant --> AITools
    AITools --> PromptTSX

    SyncHandler --> MermaidChart
    Auth --> MermaidChart

    CodeLens --> Editor
    RenderService --> Mermaid
```

## Core Components

### 1. Extension Entry Point (`src/extension.ts`)

**Responsibilities:**
- Extension activation and deactivation
- Command registration
- Provider initialization
- Event listener setup
- Authentication management

**Key Functions:**
- `activate(context: ExtensionContext)`: Main activation function (908 lines)
- Registers 15+ commands
- Initializes tree view provider
- Sets up document event handlers
- Configures authentication provider

**Location:** `src/extension.ts:1`

### 2. Preview Panel (`src/panels/previewPanel.ts`)

**Purpose:** Webview-based diagram editor and preview interface

**Features:**
- Real-time diagram rendering
- Syntax error detection and highlighting
- Pan and zoom controls
- Theme synchronization (dark/light)
- Export functionality (SVG/PNG)
- Auto-save and sync with cloud

**Communication:**
- **Extension → Webview**: Messages via `webview.postMessage()`
- **Webview → Extension**: Messages via `vscode.postMessage()`

**Message Types:**
```typescript
// Inbound (Webview → Extension)
- 'save': Save diagram content
- 'export': Export diagram as SVG/PNG
- 'sync': Sync with MermaidChart cloud
- 'error': Report rendering errors

// Outbound (Extension → Webview)
- 'update': Update diagram content
- 'theme': Theme change notification
- 'config': Configuration updates
```

### 3. Mermaid Chart Provider (`src/mermaidChartProvider.ts`)

**Purpose:** Tree view data provider for cloud diagrams

**Responsibilities:**
- Fetch projects and diagrams from MermaidChart API
- Cache diagram metadata
- Provide tree structure for VS Code sidebar
- Handle refresh operations
- Manage diagram downloads and links

**Caching Strategy:**
- In-memory cache with 10KB+ size
- Invalidated on refresh
- Partial updates for diagram changes

### 4. Authentication Provider (`src/mermaidChartAuthenticationProvider.ts`)

**Purpose:** OAuth authentication with MermaidChart service

**Flow:**
```
1. User triggers login command
2. Extension opens OAuth flow via browser
3. User authorizes on MermaidChart website
4. Callback URL returns access token
5. Extension stores session in VS Code secrets
6. API client uses token for authenticated requests
```

**Auto-logout:**
- Triggers on 401/403 responses from API
- Clears stored session
- Prompts user to re-authenticate

### 5. API Client (`src/mermaidChartVSCode.ts`)

**Purpose:** Wrapper around MermaidChart SDK

**Responsibilities:**
- Initialize SDK with base URL and auth token
- Handle API errors (auto-logout on 403/401)
- Provide type-safe API methods
- Manage request/response transformation

**Key Methods:**
```typescript
- getProjects(): Fetch user projects
- getDocument(documentId): Get diagram by ID
- updateDocument(documentId, data): Update diagram
- createDocument(data): Create new diagram
```

**Location:** `src/mermaidChartVSCode.ts:1-224`

### 6. Render Service (`src/services/renderService.ts`)

**Purpose:** Export diagrams to SVG and PNG formats

**Technology:**
- **Puppeteer**: Headless browser for rendering
- **Mermaid.js**: Server-side diagram rendering
- **File I/O**: Write exported files to disk

**Export Process:**
```
1. Create temporary HTML with Mermaid diagram
2. Launch headless browser (Puppeteer)
3. Render diagram in browser
4. Extract SVG or capture PNG screenshot
5. Save to user-selected location
6. Clean up resources
```

### 7. Syntax Highlighter (`src/syntaxHighlighter.ts`)

**Purpose:** Real-time syntax highlighting for Mermaid code

**Features:**
- Token-based highlighting using TextMate grammars
- Diagram type detection
- Error token identification
- Theme-aware color schemes

**Grammars:** Located in `syntaxes/` directory
- 25+ diagram-specific grammar files
- Markdown embedding support
- Custom scopes for Mermaid keywords

### 8. Event Handlers (`src/eventHandlers.ts`)

**Purpose:** Respond to document and workspace events

**Events:**
- `onDidChangeTextDocument`: Trigger preview updates
- `onDidSaveTextDocument`: Auto-sync with cloud (if configured)
- `onDidCloseTextDocument`: Clean up resources
- `onDidChangeActiveTextEditor`: Update context

## Data Flow

### Local Editing Flow

```
User Types in Editor
    ↓
Document Change Event
    ↓
Debounced Update (300ms)
    ↓
Parse Diagram Code
    ↓
Send to Preview Webview
    ↓
Mermaid.js Rendering
    ↓
Display/Error Feedback
```

### Cloud Sync Flow

```
User Saves File (Ctrl+S)
    ↓
Check for MermaidChart ID in frontmatter
    ↓
If ID exists:
    ↓
Fetch latest version from cloud
    ↓
Compare versions (conflict detection)
    ↓
If conflict → Prompt user for resolution
If no conflict → Upload new version
    ↓
Update cloud diagram
    ↓
Show success notification
```

### AI Diagram Generation Flow

```
User: @mermaid-chart "create a flowchart..."
    ↓
Chat Participant Activated
    ↓
Delegate to @mermaid-chart/vscode-utils
    ↓
Analyze user prompt + context files
    ↓
Send to LLM (GPT-4o via Copilot)
    ↓
Generate Mermaid code
    ↓
Validate syntax (Validation Tool)
    ↓
Preview diagram (Preview Tool)
    ↓
User reviews and accepts/modifies
```

## Key Design Decisions

### 1. Webview for Preview (vs. Text Decoration)

**Decision:** Use VS Code webview for diagram preview instead of inline decorations.

**Rationale:**
- Full control over rendering environment
- Support for complex interactions (pan, zoom, export)
- Consistent cross-platform behavior
- Isolation from editor content

**Trade-offs:**
- Higher memory usage
- Communication overhead via messages
- Requires separate Svelte build process

### 2. Svelte for Webview UI

**Decision:** Use Svelte instead of React or vanilla JS.

**Rationale:**
- Smaller bundle size (important for extension performance)
- Reactive by default (simplified state management)
- Excellent TypeScript support
- Familiar HTML-like syntax

**Alternative Considered:** React (rejected due to bundle size)

### 3. ESBuild + Webpack Dual Build

**Decision:** Use ESBuild for extension, Webpack for markdown preview.

**Rationale:**
- ESBuild: Fast TypeScript compilation and minification
- Webpack: Required for markdown-it plugin integration
- Separation of concerns (extension vs. markdown preview)

**Alternative Considered:** Single bundler (rejected due to specific requirements)

### 4. Mermaid.js Version Pinning

**Decision:** Pin to specific Mermaid.js beta version (`11.12.0-b.2`).

**Rationale:**
- As Mermaid.js creators, early access to new features
- Controlled updates with testing
- Stability for production users

**Update Process:**
- Test new Mermaid.js releases internally
- Update package.json and test suite
- Release extension update

### 5. Delegated AI Implementation

**Decision:** Delegate AI chat to external package (`@mermaid-chart/vscode-utils`).

**Rationale:**
- Shared AI logic across multiple tools
- Faster iteration on AI prompts
- Separate versioning for AI features
- Reduced extension bundle size

**Implementation:** See `src/commercial/ai/chatParticipant.ts:8`

### 6. OAuth Authentication

**Decision:** Use OAuth instead of API keys.

**Rationale:**
- Better security (no stored passwords)
- Standard industry practice
- Revocable access
- VS Code built-in secret storage

**Implementation:** `src/mermaidChartAuthenticationProvider.ts:1`

## Technology Stack

### Extension Core

- **Language:** TypeScript 4.9.5 (strict mode)
- **Runtime:** Node.js 18.x
- **API:** VS Code Extension API 1.77.0+
- **Bundler:** ESBuild 0.18.13

### Webview Frontend

- **Framework:** Svelte 5.17.3
- **Build Tool:** Vite
- **Styling:** CSS (scoped components)
- **Pan/Zoom:** @panzoom/panzoom 4.5.1

### Diagram Rendering

- **Core:** @mermaid-chart/mermaid 11.12.0-b.2
- **Layout Engine:** @mermaid-chart/layout-elk 0.1.7-b.2
- **Icons:** Iconify (AWS, Azure, GCP, Font Awesome, MDI)
- **Font:** Recursive Variable Font

### Cloud Integration

- **SDK:** @mermaidchart/sdk 0.2.1
- **HTTP Client:** Axios 1.7.9
- **Authentication:** VS Code AuthenticationProvider API

### AI Integration

- **Copilot Utils:** @vscode/chat-extension-utils
- **Prompt Framework:** @vscode/prompt-tsx 0.3.0-alpha.12
- **AI Library:** @mermaid-chart/vscode-utils 1.3.7

### Export

- **Browser Automation:** Puppeteer 23.11.1
- **SVG:** Native Mermaid.js output
- **PNG:** Puppeteer screenshot API

## Extension Lifecycle

### Activation

```typescript
// src/extension.ts
export function activate(context: ExtensionContext) {
  // 1. Initialize API client (if authenticated)
  const client = new MermaidChartVSCode();

  // 2. Register authentication provider
  context.subscriptions.push(
    vscode.authentication.registerAuthenticationProvider(...)
  );

  // 3. Register tree view provider
  const provider = new MermaidChartProvider(client);
  vscode.window.registerTreeDataProvider('mermaidChart', provider);

  // 4. Register commands (15+)
  context.subscriptions.push(
    vscode.commands.registerCommand('mermaidChart.preview', ...),
    vscode.commands.registerCommand('mermaidChart.login', ...),
    // ... more commands
  );

  // 5. Setup event listeners
  vscode.workspace.onDidChangeTextDocument(handleDocumentChange);
  vscode.workspace.onDidSaveTextDocument(handleDocumentSave);

  // 6. Register AI chat participant
  vscode.chat.createChatParticipant('mermaid-chart', handler);

  // 7. Register language model tools
  vscode.languageModelTools.register(...);
}
```

### Deactivation

```typescript
export function deactivate() {
  // Clean up resources
  // Dispose subscriptions (automatic via context.subscriptions)
  // Close open panels
  // Cancel pending operations
}
```

## Webview Architecture

### Communication Protocol

**Message Format:**
```typescript
interface WebviewMessage {
  type: string;      // Message type identifier
  payload?: any;     // Optional data payload
}
```

**Extension → Webview:**
```typescript
previewPanel.webview.postMessage({
  type: 'update',
  payload: {
    code: diagramCode,
    theme: currentTheme,
    zoom: zoomLevel
  }
});
```

**Webview → Extension:**
```typescript
// In webview (Svelte)
vscode.postMessage({
  type: 'save',
  payload: {
    code: updatedCode,
    diagramId: 'abc-123'
  }
});
```

### State Management

**Webview State:**
- Diagram code (synced with editor)
- Zoom level (persisted)
- Pan position (persisted)
- Theme (synced with VS Code)
- Error state (rendering errors)

**Persistence:**
```typescript
// Save state when webview is hidden
webview.onDidDispose(() => {
  context.workspaceState.update('lastZoom', currentZoom);
});

// Restore state when webview is shown
const lastZoom = context.workspaceState.get('lastZoom', 1.0);
```

## Cloud Synchronization

### Conflict Detection

**Scenario:** User edits diagram locally while collaborator edits on web.

**Resolution Flow:**
```
1. User presses Ctrl+S (save)
2. Extension fetches latest version from cloud
3. Compare timestamps and content hashes
4. If remote is newer → Show conflict dialog
5. User chooses:
   a. Keep local (overwrite cloud)
   b. Keep remote (discard local)
   c. Manual merge (open both versions)
6. Upload resolved version
```

**Implementation:** `src/remoteSyncHandler.ts`

### Smart Sync

**Features:**
- Debounced saves (prevent excessive API calls)
- Optimistic updates (assume success)
- Automatic retry on network failure (3 attempts)
- Offline mode detection

## AI Integration

### Chat Participant Architecture

```typescript
// src/commercial/ai/chatParticipant.ts
const handler = async (
  request: vscode.ChatRequest,
  context: vscode.ChatContext,
  stream: vscode.ChatResponseStream,
  token: vscode.CancellationToken
) => {
  // Delegate to external library
  return await handleChatRequest(request, context, stream, token);
};
```

**Delegation Target:** `@mermaid-chart/vscode-utils`

### Language Model Tools

**Registered Tools:**

1. **get-syntax-docs-mermaid**
   - Provides diagram syntax documentation
   - Used by LLM before generating diagrams
   - Returns markdown documentation for specific diagram types

2. **mermaid-diagram-validator**
   - Validates Mermaid syntax
   - Returns error messages for invalid code
   - Used before preview to ensure correctness

3. **mermaid-diagram-preview**
   - Opens diagram preview
   - Supports both file URI and raw code
   - Shows visual representation to LLM (via screenshot)

**Usage by AI:**
```
User: "Create a sequence diagram showing login flow"
    ↓
LLM: get-syntax-docs-mermaid("sequenceDiagram.md")
    ↓
LLM: Generate code based on syntax docs
    ↓
LLM: mermaid-diagram-validator(generatedCode)
    ↓
If valid: mermaid-diagram-preview(generatedCode)
    ↓
Show preview to user
```

### AI Model Configuration

**Settings:**
- `mermaidChart.aiVendor`: "copilot" | "openai"
- `mermaidChart.aiModelFamily`: "gpt-4o" | "gpt-4" | "gpt-4-turbo" | "gpt-3.5-turbo"

**Recommended:** GPT-4o for best diagram generation quality

## Security Considerations

### 1. Authentication Tokens

**Storage:**
- Tokens stored in VS Code secret storage (encrypted)
- Never logged or exposed in error messages
- Automatically cleared on logout

**Transmission:**
- HTTPS only for API communication
- Tokens sent via Authorization header
- No tokens in URL parameters

### 2. Webview Content Security Policy

**Restrictions:**
- No inline scripts (nonce-based execution)
- Limited external resource loading
- Sandboxed iframe execution

**CSP Header:**
```html
<meta http-equiv="Content-Security-Policy"
      content="default-src 'none';
               script-src 'nonce-{nonce}';
               style-src 'unsafe-inline';
               img-src https: data:;">
```

### 3. User Content Sanitization

**Diagram Code:**
- No eval() or arbitrary code execution
- Mermaid.js runs in isolated rendering context
- XSS prevention in error messages

**API Responses:**
- Validate response schema
- Sanitize user-generated content before display
- Limit response size (prevent memory exhaustion)

### 4. External Dependencies

**Supply Chain Security:**
- Pin exact versions (no semver ranges)
- Use pnpm for integrity checks
- Regular dependency updates via Dependabot
- Audit via `pnpm audit`

## Performance Optimizations

### 1. Debounced Updates

**Problem:** User typing triggers many re-renders

**Solution:**
```typescript
const debouncedUpdate = debounce((code: string) => {
  updatePreview(code);
}, 300); // 300ms delay
```

### 2. Lazy Loading

- Webview HTML generated on-demand
- Syntax grammars loaded per file type
- Tree view items loaded incrementally

### 3. Caching

- **Diagram metadata**: In-memory cache (10KB+)
- **Syntax tokens**: Cached per document
- **Theme configuration**: Cached globally

### 4. Resource Limits

**Settings:**
- `mermaid.vscode.maxCharLength`: 90,000 characters (prevents DoS)
- `mermaid.vscode.maxEdges`: 1,000 edges (prevents rendering freeze)
- `mermaid.vscode.maxZoom`: 5x (500%) max zoom

## Extension Points for Future Development

### 1. Custom Diagram Types

Add new diagram types by:
1. Creating TextMate grammar
2. Registering language ID
3. Adding to diagram templates
4. Updating AI prompt context

### 2. Additional Export Formats

Support PDF, DOCX, etc. by:
1. Extending `renderService.ts`
2. Adding format-specific renderers
3. Registering new commands

### 3. Collaborative Editing

Real-time collaboration could use:
- WebSocket connection to MermaidChart
- Operational Transformation (OT) for conflict resolution
- Cursor position sharing

### 4. Offline Mode

Enhanced offline support:
- Local diagram database (IndexedDB)
- Sync queue for offline changes
- Conflict resolution on reconnect

## Troubleshooting Common Issues

### Issue: Webview not loading

**Cause:** CSP violation or bundling error

**Debug:**
1. Open Developer Tools (Help > Toggle Developer Tools)
2. Check Console for errors
3. Verify `dist-preview/bundle.js` exists
4. Rebuild webview: `cd webview && pnpm build`

### Issue: Authentication failing

**Cause:** Invalid OAuth callback or expired token

**Debug:**
1. Check `mermaidChart.baseUrl` setting
2. Verify network connectivity
3. Clear stored session: `F1 > Developer: Reload Window`
4. Check MermaidChart service status

### Issue: Diagram not rendering

**Cause:** Syntax error or Mermaid.js issue

**Debug:**
1. Check error message in preview panel
2. Validate syntax on mermaid.live
3. Update to latest Mermaid version
4. Check `maxCharLength` and `maxEdges` settings

---

## References

- **VS Code Extension API**: https://code.visualstudio.com/api
- **Mermaid.js Docs**: https://mermaid.js.org/
- **MermaidChart API**: https://www.mermaidchart.com/docs
- **Svelte Docs**: https://svelte.dev/

For questions or clarifications, please open an issue on GitHub.
