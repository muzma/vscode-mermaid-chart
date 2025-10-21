# API Documentation

This document provides detailed API documentation for key modules and interfaces in the Mermaid Chart VS Code Extension.

## Table of Contents

- [Core Modules](#core-modules)
  - [Extension Entry Point](#extension-entry-point)
  - [Preview Panel](#preview-panel)
  - [Mermaid Chart Provider](#mermaid-chart-provider)
  - [API Client](#api-client)
  - [Authentication Provider](#authentication-provider)
- [Services](#services)
  - [Render Service](#render-service)
  - [Filename Service](#filename-service)
- [Utilities](#utilities)
  - [Utility Functions](#utility-functions)
  - [Debounce](#debounce)
- [Type Definitions](#type-definitions)
- [Message Protocol](#message-protocol)
- [Extension Commands](#extension-commands)

---

## Core Modules

### Extension Entry Point

**File:** `src/extension.ts`

#### `activate(context: vscode.ExtensionContext): void`

Main extension activation function called when the extension is activated.

**Parameters:**
- `context` - VS Code extension context containing subscriptions and storage

**Returns:** `void`

**Description:**
- Initializes the extension
- Registers all commands
- Sets up providers (tree view, authentication, code lens)
- Configures event handlers
- Registers AI chat participant
- Sets up language model tools

**Example:**
```typescript
export function activate(context: vscode.ExtensionContext) {
  // Initialize API client
  const client = new MermaidChartVSCode();

  // Register providers
  const provider = new MermaidChartProvider(client);
  vscode.window.registerTreeDataProvider('mermaidChart', provider);

  // Register commands
  context.subscriptions.push(
    vscode.commands.registerCommand('mermaidChart.preview', async () => {
      await PreviewPanel.render(context);
    })
  );
}
```

#### `deactivate(): void`

Called when the extension is deactivated.

**Returns:** `void`

**Description:**
- Cleans up resources
- Disposes subscriptions (handled automatically by VS Code)
- Closes open panels

---

### Preview Panel

**File:** `src/panels/previewPanel.ts`

#### `PreviewPanel.render(context: ExtensionContext, document?: TextDocument): void`

Creates or reveals the preview panel for a Mermaid diagram.

**Parameters:**
- `context` - Extension context
- `document` (optional) - The document to preview. If not provided, uses active editor.

**Returns:** `void`

**Description:**
- Creates a new webview panel or reveals existing one
- Loads diagram code from document
- Initializes Svelte webview UI
- Sets up message handlers for webview communication

**Example:**
```typescript
// Preview current active document
PreviewPanel.render(context);

// Preview specific document
const doc = await vscode.workspace.openTextDocument(uri);
PreviewPanel.render(context, doc);
```

#### `PreviewPanel.currentPanel: PreviewPanel | undefined`

Static property holding the current active preview panel instance.

**Type:** `PreviewPanel | undefined`

**Description:**
- Singleton pattern - only one preview panel exists at a time
- `undefined` if no panel is currently open

#### Private Methods

##### `_update(): void`

Updates the webview content with the current document state.

**Description:**
- Reads diagram code from active document
- Parses frontmatter (YAML)
- Sends update message to webview
- Handles syntax errors

##### `_getWebviewContent(webview: Webview): string`

Generates the HTML content for the webview.

**Parameters:**
- `webview` - VS Code webview instance

**Returns:** `string` - HTML content

**Description:**
- Creates HTML template with CSP headers
- Includes nonce for script security
- Loads Svelte application bundle
- Injects initial state and configuration

---

### Mermaid Chart Provider

**File:** `src/mermaidChartProvider.ts`

#### Class: `MermaidChartProvider`

Implements `vscode.TreeDataProvider<TreeItem>` for the Mermaid Chart sidebar.

##### Constructor

```typescript
constructor(client: MermaidChartVSCode)
```

**Parameters:**
- `client` - API client for MermaidChart service

##### Properties

- `onDidChangeTreeData: vscode.Event<TreeItem | undefined>` - Event emitter for tree updates
- Private `_onDidChangeTreeData: vscode.EventEmitter<TreeItem | undefined>` - Internal event emitter
- Private `projectsCache: Map<string, Project>` - Cached projects
- Private `documentsCache: Map<string, Document[]>` - Cached documents per project

##### Methods

###### `getTreeItem(element: TreeItem): TreeItem`

Returns the UI representation of a tree item.

**Parameters:**
- `element` - Tree item to render

**Returns:** `TreeItem` - The same item (pass-through)

**Description:**
- Required by `TreeDataProvider` interface
- Returns the element as-is

###### `getChildren(element?: TreeItem): Promise<TreeItem[]>`

Returns child items for a given element.

**Parameters:**
- `element` (optional) - Parent item. If undefined, returns root items (projects).

**Returns:** `Promise<TreeItem[]>` - Array of child items

**Description:**
- Root level: Returns list of projects
- Project level: Returns list of documents in the project
- Document level: No children

**Example:**
```typescript
// Get all projects
const projects = await provider.getChildren();

// Get documents in a project
const documents = await provider.getChildren(projectItem);
```

###### `refresh(): void`

Refreshes the tree view by clearing caches and triggering a reload.

**Returns:** `void`

**Description:**
- Clears `projectsCache` and `documentsCache`
- Fires `onDidChangeTreeData` event
- Triggers UI refresh

**Example:**
```typescript
// Refresh tree view after sync
await syncDiagram();
provider.refresh();
```

###### `getDocument(documentId: string): Promise<Document | undefined>`

Fetches a specific document by ID from the cache or API.

**Parameters:**
- `documentId` - UUID of the document

**Returns:** `Promise<Document | undefined>` - The document, or undefined if not found

**Description:**
- Checks cache first
- Falls back to API call if not cached
- Updates cache with result

---

### API Client

**File:** `src/mermaidChartVSCode.ts`

#### Class: `MermaidChartVSCode`

Wrapper around the MermaidChart SDK with authentication and error handling.

##### Constructor

```typescript
constructor(baseUrl?: string, accessToken?: string)
```

**Parameters:**
- `baseUrl` (optional) - Base URL for MermaidChart API (default: from settings)
- `accessToken` (optional) - OAuth access token (default: from session)

##### Methods

###### `async getProjects(): Promise<Project[]>`

Fetches all projects for the authenticated user.

**Returns:** `Promise<Project[]>` - Array of projects

**Throws:**
- Error if not authenticated (triggers auto-logout on 401/403)
- Network errors

**Example:**
```typescript
const client = new MermaidChartVSCode();
try {
  const projects = await client.getProjects();
  console.log(`Found ${projects.length} projects`);
} catch (error) {
  vscode.window.showErrorMessage('Failed to fetch projects');
}
```

###### `async getDocument(documentId: string): Promise<Document>`

Fetches a specific document by ID.

**Parameters:**
- `documentId` - UUID of the document

**Returns:** `Promise<Document>` - The document object

**Throws:**
- Error if document not found (404)
- Error if not authenticated (401/403)

**Example:**
```typescript
const doc = await client.getDocument('abc-123-def-456');
console.log(doc.title);
console.log(doc.code);
```

###### `async updateDocument(documentId: string, data: Partial<Document>): Promise<Document>`

Updates a document on MermaidChart.

**Parameters:**
- `documentId` - UUID of the document to update
- `data` - Partial document object with fields to update

**Returns:** `Promise<Document>` - The updated document

**Throws:**
- Error if document not found (404)
- Error if not authenticated (401/403)
- Validation errors (400)

**Example:**
```typescript
await client.updateDocument('abc-123', {
  code: 'graph TD\n  A-->B',
  title: 'Updated Flowchart'
});
```

###### `async createDocument(projectId: string, data: NewDocument): Promise<Document>`

Creates a new document in a project.

**Parameters:**
- `projectId` - UUID of the parent project
- `data` - New document data (title, code, etc.)

**Returns:** `Promise<Document>` - The created document

**Throws:**
- Error if project not found (404)
- Error if not authenticated (401/403)
- Validation errors (400)

**Example:**
```typescript
const newDoc = await client.createDocument('project-123', {
  title: 'My Flowchart',
  code: 'graph TD\n  A-->B',
  diagramType: 'flowchart'
});
```

###### Private: `_handleApiError(error: any): void`

Handles API errors and triggers auto-logout on authentication failures.

**Parameters:**
- `error` - Error object from API call

**Returns:** `void`

**Description:**
- Checks for 401/403 status codes
- Triggers `mermaidChart.logout` command
- Re-throws error for caller to handle

---

### Authentication Provider

**File:** `src/mermaidChartAuthenticationProvider.ts`

#### Class: `MermaidChartAuthenticationProvider`

Implements `vscode.AuthenticationProvider` for OAuth authentication.

##### Properties

- `onDidChangeSessions: vscode.Event<AuthenticationSessionsChangeEvent>` - Event for session changes
- Private `_sessionChangeEmitter: vscode.EventEmitter` - Internal event emitter

##### Methods

###### `async getSessions(scopes?: string[]): Promise<AuthenticationSession[]>`

Returns current authentication sessions.

**Parameters:**
- `scopes` (optional) - OAuth scopes (not used currently)

**Returns:** `Promise<AuthenticationSession[]>` - Array of active sessions

**Description:**
- Retrieves stored session from VS Code secret storage
- Returns empty array if no session exists

###### `async createSession(scopes: string[]): Promise<AuthenticationSession>`

Creates a new authentication session via OAuth flow.

**Parameters:**
- `scopes` - OAuth scopes to request

**Returns:** `Promise<AuthenticationSession>` - New authentication session

**Description:**
- Opens browser to MermaidChart OAuth page
- Waits for callback with access token
- Stores session in secret storage
- Fires `onDidChangeSessions` event

**Example:**
```typescript
const session = await authProvider.createSession(['read', 'write']);
console.log(session.accessToken);
```

###### `async removeSession(sessionId: string): Promise<void>`

Removes an authentication session (logout).

**Parameters:**
- `sessionId` - ID of session to remove

**Returns:** `Promise<void>`

**Description:**
- Removes session from secret storage
- Fires `onDidChangeSessions` event
- Clears API client credentials

---

## Services

### Render Service

**File:** `src/services/renderService.ts`

#### `async exportDiagram(code: string, format: 'svg' | 'png', outputPath: string): Promise<void>`

Exports a Mermaid diagram to SVG or PNG format.

**Parameters:**
- `code` - Mermaid diagram code
- `format` - Export format ('svg' or 'png')
- `outputPath` - Absolute path where file should be saved

**Returns:** `Promise<void>`

**Throws:**
- Error if rendering fails
- File system errors

**Description:**
- Uses Puppeteer to render diagram in headless browser
- Extracts SVG from rendered output
- For PNG, captures screenshot
- Writes file to specified path

**Example:**
```typescript
import { exportDiagram } from './services/renderService';

await exportDiagram(
  'graph TD\n  A-->B',
  'png',
  '/path/to/output.png'
);
```

#### `async renderToSVG(code: string): Promise<string>`

Renders a Mermaid diagram to SVG string.

**Parameters:**
- `code` - Mermaid diagram code

**Returns:** `Promise<string>` - SVG markup as string

**Throws:**
- Error if rendering fails
- Syntax errors in diagram code

**Example:**
```typescript
const svg = await renderToSVG('graph TD\n  A-->B');
console.log(svg); // <svg>...</svg>
```

---

### Filename Service

**File:** `src/services/filenameService.ts`

#### `generateFilename(diagramCode: string, extension: string): string`

Generates a filename based on diagram content.

**Parameters:**
- `diagramCode` - Mermaid diagram code
- `extension` - File extension (e.g., 'svg', 'png')

**Returns:** `string` - Generated filename

**Description:**
- Extracts title from frontmatter if present
- Falls back to diagram type (e.g., 'flowchart')
- Adds timestamp to ensure uniqueness
- Sanitizes filename for file system

**Example:**
```typescript
const filename = generateFilename('graph TD\n  A-->B', 'svg');
// Returns: "flowchart_2025-10-21_143022.svg"

const withTitle = generateFilename(
  '---\ntitle: My Diagram\n---\ngraph TD\n  A-->B',
  'png'
);
// Returns: "my_diagram_2025-10-21_143022.png"
```

---

## Utilities

### Utility Functions

**File:** `src/util.ts`

#### `extractDiagramCode(document: TextDocument): string`

Extracts Mermaid diagram code from a document.

**Parameters:**
- `document` - VS Code text document

**Returns:** `string` - Mermaid diagram code (without frontmatter comments)

**Description:**
- Reads full document text
- Removes comment-wrapped frontmatter
- Returns clean diagram code

**Example:**
```typescript
const code = extractDiagramCode(activeEditor.document);
console.log(code); // "graph TD\n  A-->B"
```

#### `insertMermaidChartId(editor: TextEditor, documentId: string): void`

Inserts a MermaidChart document ID as a comment in the active editor.

**Parameters:**
- `editor` - VS Code text editor
- `documentId` - UUID of MermaidChart document

**Returns:** `void`

**Description:**
- Inserts YAML frontmatter with document ID
- Places at cursor position or beginning of file
- Format: `<!--\nid: {documentId}\n-->`

**Example:**
```typescript
insertMermaidChartId(vscode.window.activeTextEditor, 'abc-123');
// Inserts: <!--
//          id: abc-123
//          -->
```

#### `getMermaidChartIdFromDocument(document: TextDocument): string | undefined`

Extracts MermaidChart document ID from a document.

**Parameters:**
- `document` - VS Code text document

**Returns:** `string | undefined` - Document ID if found, undefined otherwise

**Description:**
- Parses frontmatter YAML
- Looks for `id` field
- Returns undefined if no frontmatter or no ID

**Example:**
```typescript
const docId = getMermaidChartIdFromDocument(document);
if (docId) {
  console.log(`Connected to cloud diagram: ${docId}`);
}
```

#### `detectDiagramType(code: string): string`

Detects the type of Mermaid diagram from code.

**Parameters:**
- `code` - Mermaid diagram code

**Returns:** `string` - Diagram type (e.g., 'flowchart', 'sequenceDiagram', 'classDiagram')

**Description:**
- Parses first line of diagram code
- Matches against known diagram type keywords
- Returns 'unknown' if type cannot be determined

**Example:**
```typescript
const type = detectDiagramType('graph TD\n  A-->B');
console.log(type); // "flowchart"

const type2 = detectDiagramType('sequenceDiagram\n  Alice->>Bob: Hello');
console.log(type2); // "sequenceDiagram"
```

---

### Debounce

**File:** `src/utils/debounce.ts`

#### `debounce<T extends (...args: any[]) => any>(func: T, wait: number): (...args: Parameters<T>) => void`

Creates a debounced version of a function.

**Type Parameters:**
- `T` - Function type

**Parameters:**
- `func` - Function to debounce
- `wait` - Wait time in milliseconds

**Returns:** Debounced function

**Description:**
- Delays function execution until after `wait` ms of inactivity
- Cancels previous execution if called again within wait period
- Useful for handling frequent events (e.g., typing)

**Example:**
```typescript
import { debounce } from './utils/debounce';

const updatePreview = debounce((code: string) => {
  // This will only execute 300ms after the last call
  renderDiagram(code);
}, 300);

// User types rapidly
updatePreview('graph TD\n  A'); // Cancelled
updatePreview('graph TD\n  A-'); // Cancelled
updatePreview('graph TD\n  A->'); // Cancelled
updatePreview('graph TD\n  A->B'); // Executes after 300ms
```

---

## Type Definitions

**File:** `src/types.ts`

### Core Types

#### `Document`

Represents a MermaidChart document.

```typescript
interface Document {
  documentID: string;        // UUID
  projectID: string;         // Parent project UUID
  title: string;             // Document title
  code: string;              // Mermaid diagram code
  diagramType: string;       // Type (flowchart, sequence, etc.)
  createdAt: string;         // ISO timestamp
  updatedAt: string;         // ISO timestamp
  theme?: string;            // Mermaid theme
  config?: Record<string, any>; // Mermaid config
}
```

#### `Project`

Represents a MermaidChart project.

```typescript
interface Project {
  projectID: string;         // UUID
  title: string;             // Project title
  description?: string;      // Optional description
  createdAt: string;         // ISO timestamp
  updatedAt: string;         // ISO timestamp
}
```

#### `DiagramConfig`

Configuration for diagram rendering.

```typescript
interface DiagramConfig {
  theme: string;             // Mermaid theme (dark, light, etc.)
  maxEdges: number;          // Maximum edges allowed
  maxCharLength: number;     // Maximum character count
  maxZoom: number;           // Maximum zoom level (multiplier)
}
```

### Webview Message Types

#### `WebviewMessage`

Base message type for webview communication.

```typescript
interface WebviewMessage {
  type: string;              // Message type identifier
  payload?: any;             // Optional data payload
}
```

#### `UpdateMessage`

Message to update diagram in webview.

```typescript
interface UpdateMessage extends WebviewMessage {
  type: 'update';
  payload: {
    code: string;            // Diagram code
    theme: string;           // Current theme
    zoom?: number;           // Zoom level
    documentId?: string;     // MermaidChart document ID
  };
}
```

#### `SaveMessage`

Message from webview to save diagram.

```typescript
interface SaveMessage extends WebviewMessage {
  type: 'save';
  payload: {
    code: string;            // Updated diagram code
    documentId?: string;     // MermaidChart document ID
  };
}
```

#### `ErrorMessage`

Message from webview reporting errors.

```typescript
interface ErrorMessage extends WebviewMessage {
  type: 'error';
  payload: {
    message: string;         // Error message
    line?: number;           // Error line number
    column?: number;         // Error column number
  };
}
```

---

## Message Protocol

### Extension → Webview Messages

#### Update Diagram

```typescript
webview.postMessage({
  type: 'update',
  payload: {
    code: 'graph TD\n  A-->B',
    theme: 'dark',
    zoom: 1.5
  }
});
```

#### Change Theme

```typescript
webview.postMessage({
  type: 'theme',
  payload: {
    theme: 'dark' // or 'light'
  }
});
```

#### Update Configuration

```typescript
webview.postMessage({
  type: 'config',
  payload: {
    maxZoom: 5,
    maxEdges: 1000,
    maxCharLength: 90000
  }
});
```

### Webview → Extension Messages

#### Save Diagram

```typescript
vscode.postMessage({
  type: 'save',
  payload: {
    code: 'graph TD\n  A-->B',
    documentId: 'abc-123'
  }
});
```

#### Export Diagram

```typescript
vscode.postMessage({
  type: 'export',
  payload: {
    format: 'png', // or 'svg'
    code: 'graph TD\n  A-->B'
  }
});
```

#### Sync with Cloud

```typescript
vscode.postMessage({
  type: 'sync',
  payload: {
    documentId: 'abc-123',
    code: 'graph TD\n  A-->B'
  }
});
```

#### Report Error

```typescript
vscode.postMessage({
  type: 'error',
  payload: {
    message: 'Syntax error in diagram',
    line: 5,
    column: 10
  }
});
```

---

## Extension Commands

All commands are registered in `src/extension.ts` and can be invoked via:
- Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`)
- Keyboard shortcuts
- Context menus
- Programmatically via `vscode.commands.executeCommand()`

### Command Reference

#### `mermaidChart.createMermaidFile`

Creates a new Mermaid diagram file.

**Returns:** `Promise<void>`

**Usage:**
```typescript
await vscode.commands.executeCommand('mermaidChart.createMermaidFile');
```

#### `mermaidChart.preview`

Opens preview panel for current Mermaid diagram.

**Returns:** `Promise<void>`

**Usage:**
```typescript
await vscode.commands.executeCommand('mermaidChart.preview');
```

#### `mermaidChart.login`

Initiates login flow to MermaidChart.

**Returns:** `Promise<void>`

**Usage:**
```typescript
await vscode.commands.executeCommand('mermaidChart.login');
```

#### `mermaidChart.logout`

Logs out from MermaidChart.

**Returns:** `Promise<void>`

**Usage:**
```typescript
await vscode.commands.executeCommand('mermaidChart.logout');
```

#### `mermaidChart.syncDiagramWithMermaid`

Syncs current diagram with MermaidChart cloud.

**Returns:** `Promise<void>`

**Usage:**
```typescript
await vscode.commands.executeCommand('mermaidChart.syncDiagramWithMermaid');
```

**Triggered by:**
- `Ctrl+S` / `Cmd+S` on Mermaid files (if connected to cloud)

#### `mermaidChart.refresh`

Refreshes the MermaidChart tree view.

**Returns:** `Promise<void>`

**Usage:**
```typescript
await vscode.commands.executeCommand('mermaidChart.refresh');
```

#### `mermaidChart.connectDiagramToMermaidChart`

Connects current diagram to a MermaidChart document.

**Returns:** `Promise<void>`

**Usage:**
```typescript
await vscode.commands.executeCommand('mermaidChart.connectDiagramToMermaidChart');
```

#### `mermaidChart.openCopilotChat`

Opens GitHub Copilot chat with Mermaid context.

**Returns:** `Promise<void>`

**Usage:**
```typescript
await vscode.commands.executeCommand('mermaidChart.openCopilotChat');
```

#### `mermaidChart.generateCloudDiagram`

Generates cloud architecture diagram using AI.

**Returns:** `Promise<void>`

**Usage:**
```typescript
await vscode.commands.executeCommand('mermaidChart.generateCloudDiagram');
```

#### `mermaidChart.generateERDiagram`

Generates entity relationship diagram using AI.

**Returns:** `Promise<void>`

**Usage:**
```typescript
await vscode.commands.executeCommand('mermaidChart.generateERDiagram');
```

#### `mermaidChart.generateDockerDiagram`

Generates Docker architecture diagram using AI.

**Returns:** `Promise<void>`

**Usage:**
```typescript
await vscode.commands.executeCommand('mermaidChart.generateDockerDiagram');
```

---

## Configuration API

Access extension settings via `vscode.workspace.getConfiguration()`:

```typescript
const config = vscode.workspace.getConfiguration('mermaidChart');

// Get base URL
const baseUrl = config.get<string>('baseUrl', 'https://www.mermaidchart.com');

// Get theme settings
const darkTheme = config.get<string>('vscode.dark', 'redux-dark');
const lightTheme = config.get<string>('vscode.light', 'redux');

// Get limits
const maxZoom = config.get<number>('vscode.maxZoom', 5);
const maxEdges = config.get<number>('vscode.maxEdges', 1000);
const maxCharLength = config.get<number>('vscode.maxCharLength', 90000);

// Get AI settings
const aiVendor = config.get<string>('aiVendor', 'copilot');
const aiModel = config.get<string>('aiModelFamily', 'gpt-4o');
```

### Update Configuration

```typescript
await config.update('vscode.maxZoom', 10, vscode.ConfigurationTarget.Global);
```

---

## Extension Context Storage

### Workspace State

Persistent storage scoped to current workspace:

```typescript
// Store value
await context.workspaceState.update('lastZoom', 1.5);

// Retrieve value
const lastZoom = context.workspaceState.get<number>('lastZoom', 1.0);
```

### Global State

Persistent storage across all workspaces:

```typescript
// Store value
await context.globalState.update('hasShownWelcome', true);

// Retrieve value
const hasShown = context.globalState.get<boolean>('hasShownWelcome', false);
```

### Secret Storage

Secure storage for sensitive data (e.g., tokens):

```typescript
// Store secret
await context.secrets.store('mermaidChart.token', accessToken);

// Retrieve secret
const token = await context.secrets.get('mermaidChart.token');

// Delete secret
await context.secrets.delete('mermaidChart.token');
```

---

## Error Handling

### Best Practices

1. **Always catch errors in command handlers:**

```typescript
context.subscriptions.push(
  vscode.commands.registerCommand('mermaidChart.myCommand', async () => {
    try {
      await performOperation();
    } catch (error) {
      vscode.window.showErrorMessage(`Operation failed: ${error.message}`);
      console.error(error);
    }
  })
);
```

2. **Handle API errors gracefully:**

```typescript
try {
  const document = await client.getDocument(docId);
} catch (error) {
  if (error.response?.status === 404) {
    vscode.window.showWarningMessage('Diagram not found');
  } else if (error.response?.status === 401) {
    // Auto-logout handled by client
    vscode.window.showErrorMessage('Please log in again');
  } else {
    vscode.window.showErrorMessage('Failed to fetch diagram');
  }
}
```

3. **Use appropriate notification methods:**

```typescript
// Error (red icon, critical issues)
vscode.window.showErrorMessage('Failed to save diagram');

// Warning (yellow icon, non-critical issues)
vscode.window.showWarningMessage('Diagram has syntax errors');

// Information (blue icon, success messages)
vscode.window.showInformationMessage('Diagram synced successfully');
```

---

## Testing

### Unit Tests

Test individual functions in isolation:

```typescript
import * as assert from 'assert';
import { detectDiagramType } from '../util';

suite('Utility Function Tests', () => {
  test('detectDiagramType - flowchart', () => {
    const type = detectDiagramType('graph TD\n  A-->B');
    assert.strictEqual(type, 'flowchart');
  });

  test('detectDiagramType - sequence', () => {
    const type = detectDiagramType('sequenceDiagram\n  A->>B');
    assert.strictEqual(type, 'sequenceDiagram');
  });
});
```

### Integration Tests

Test extension commands and interactions:

```typescript
import * as vscode from 'vscode';
import * as assert from 'assert';

suite('Extension Command Tests', () => {
  test('Create diagram command', async () => {
    await vscode.commands.executeCommand('mermaidChart.createMermaidFile');

    const editor = vscode.window.activeTextEditor;
    assert.ok(editor);
    assert.strictEqual(editor.document.languageId, 'mermaid');
  });
});
```

---

## Deprecated APIs

None currently. This extension uses stable VS Code APIs from version 1.77.0+.

---

## Future API Additions

Planned features that may introduce new APIs:

1. **Diagram Templates API**: Programmatic access to diagram templates
2. **Custom Renderer API**: Allow extensions to register custom Mermaid renderers
3. **Collaboration API**: Real-time collaboration events
4. **Export Plugin API**: Register custom export formats

---

For questions or clarifications, please open an issue on GitHub or refer to the [CONTRIBUTING.md](./CONTRIBUTING.md) guide.
