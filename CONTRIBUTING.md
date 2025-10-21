# Contributing to Mermaid Chart VS Code Extension

Thank you for your interest in contributing to the official Mermaid Chart extension for VS Code! This document provides guidelines and instructions for developers who want to contribute to the project.

## Table of Contents

- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Project Structure](#project-structure)
- [Building the Extension](#building-the-extension)
- [Running and Debugging](#running-and-debugging)
- [Testing](#testing)
- [Code Style and Standards](#code-style-and-standards)
- [Submitting Changes](#submitting-changes)
- [Release Process](#release-process)

## Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js**: Version 18.x or higher
- **pnpm**: Version 9.7.1 or higher (specified in `packageManager` field)
- **VS Code**: Version 1.77.0 or higher
- **Git**: For version control

### Fork and Clone

1. Fork the repository on GitHub
2. Clone your fork locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/vscode-mermaid-chart.git
   cd vscode-mermaid-chart
   ```

## Development Setup

### Install Dependencies

The project uses `pnpm` as the package manager:

```bash
# Install pnpm globally if you haven't already
npm install -g pnpm@9.7.1

# Install project dependencies
pnpm install
```

This will install dependencies for both the main extension and the webview subproject.

### Environment Configuration

The extension connects to MermaidChart service. The default base URL is `https://www.mermaidchart.com`, which can be configured via the `mermaidChart.baseUrl` setting.

For local development against a local MermaidChart instance, you can modify this setting in your VS Code user settings.

## Project Structure

```
vscode-mermaid-chart/
├── src/                        # Main extension source code (TypeScript)
│   ├── extension.ts            # Extension entry point
│   ├── panels/                 # Webview panels (preview, login)
│   ├── commercial/             # Commercial features (AI, sync)
│   ├── commands/               # Command implementations
│   ├── constants/              # Constants and templates
│   ├── services/               # Core services (rendering, filename)
│   └── previewmarkdown/        # Markdown preview integration
│
├── webview/                    # Svelte-based webview UI
│   ├── src/
│   │   ├── App.svelte          # Main UI component
│   │   └── services/           # Frontend services
│   └── package.json            # Webview dependencies
│
├── syntaxes/                   # TextMate grammars for syntax highlighting
├── themes/                     # VS Code color themes
├── build/                      # Build configuration
├── out/                        # Compiled output (generated)
└── dist-preview/               # Markdown preview bundle (generated)
```

### Key Files

- **src/extension.ts** (908 lines): Main extension activation and command registration
- **src/panels/previewPanel.ts**: Webview panel for diagram preview and editing
- **src/mermaidChartVSCode.ts**: API client wrapper for MermaidChart SDK
- **src/mermaidChartProvider.ts**: Tree view data provider for cloud diagrams
- **webview/src/App.svelte**: Main Svelte component for the diagram editor UI

## Building the Extension

### Development Build

```bash
# Build everything (extension + webview + markdown preview)
pnpm compile

# Watch mode for TypeScript (type checking only)
pnpm watch
```

### Production Build

```bash
# Full production build with minification
pnpm vscode:prepublish
```

This command will:
1. Build the webview Svelte application
2. Bundle markdown preview scripts with Webpack
3. Type-check TypeScript code
4. Bundle and minify the extension code with ESBuild

### Build Outputs

- **out/extension.js**: Main extension bundle (entry point)
- **dist-preview/bundle.js**: Markdown preview scripts
- **webview/public/build/**: Webview Svelte app build

## Running and Debugging

### Launch Extension in Debug Mode

1. Open the project in VS Code
2. Press `F5` or go to **Run > Start Debugging**
3. A new VS Code Extension Development Host window will open
4. The extension will be active in this window

### Debugging Tips

- Set breakpoints in TypeScript files in `src/`
- Use `console.log()` for webview debugging (check Developer Tools)
- Open Developer Tools in the Extension Development Host: **Help > Toggle Developer Tools**
- For webview debugging, use: **Developer: Open Webview Developer Tools**

### Reload Extension

After making changes:
- Press `Ctrl+R` (Windows/Linux) or `Cmd+R` (Mac) in the Extension Development Host to reload
- Or use the "Reload Window" command

## Testing

### Run Tests

```bash
# Run linter
pnpm lint

# Run tests
pnpm test
```

### Writing Tests

Tests are located in `src/test/suite/`. The project uses:
- **Mocha**: Test framework
- **@vscode/test-electron**: VS Code extension testing utilities

Example test structure:

```typescript
import * as assert from 'assert';
import * as vscode from 'vscode';

suite('Extension Test Suite', () => {
  test('Sample test', () => {
    assert.strictEqual(-1, [1, 2, 3].indexOf(5));
  });
});
```

## Code Style and Standards

### TypeScript

- **Strict mode**: Enabled in `tsconfig.json`
- **Target**: ES2020
- **Module**: CommonJS for extension, ESNext for webview
- Use explicit types where beneficial
- Prefer `const` over `let`

### Linting

The project uses ESLint with TypeScript support:

```bash
# Run linter
pnpm lint

# Auto-fix issues (where possible)
pnpm lint --fix
```

Configuration: `.eslintrc.json`

### Code Organization

- **One class/interface per file** where practical
- **Group related functionality** in dedicated directories
- **Use meaningful names** for files, functions, and variables
- **Add comments** for complex logic and public APIs

### Commit Messages

Follow conventional commit format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

Example:
```
feat(preview): add export to PDF functionality

Adds ability to export diagrams as PDF files using Puppeteer
for high-quality rendering.

Closes #123
```

## Submitting Changes

### Pull Request Process

1. **Create a branch** from `main`:
   ```bash
   git checkout -b feat/your-feature-name
   ```

2. **Make your changes** following the code style guidelines

3. **Test your changes**:
   ```bash
   pnpm lint
   pnpm test
   ```

4. **Commit your changes** with clear commit messages

5. **Push to your fork**:
   ```bash
   git push origin feat/your-feature-name
   ```

6. **Open a Pull Request** on GitHub:
   - Provide a clear title and description
   - Reference any related issues
   - Include screenshots/GIFs for UI changes
   - Ensure CI checks pass

### PR Review Checklist

Before submitting, ensure:
- [ ] Code follows project style guidelines
- [ ] All tests pass
- [ ] New functionality includes tests
- [ ] Documentation is updated (if needed)
- [ ] No console errors or warnings
- [ ] Extension loads without errors in Extension Development Host
- [ ] Feature works with both light and dark themes
- [ ] Changelog is updated (for significant changes)

## Release Process

Releases are managed by maintainers. The process involves:

1. **Version bump** in `package.json`
2. **Update CHANGELOG.md** with release notes
3. **Build and package**:
   ```bash
   pnpm vscode:prepublish
   pnpm package
   ```
4. **Publish to marketplace**:
   ```bash
   pnpm publish
   ```

## Working with Specific Components

### Adding a New Diagram Type

1. **Add language definition** in `package.json`:
   ```json
   {
     "id": "mermaid.newDiagram",
     "aliases": ["Mermaid New Diagram"],
     "extensions": [".mmd", ".mermaid"]
   }
   ```

2. **Create TextMate grammar** in `syntaxes/mermaid-newDiagram.tmLanguage.json`

3. **Register grammar** in `package.json` under `grammars`

4. **Add to diagram templates** in `src/constants/diagramTemplates.ts`

5. **Update documentation** in README.md

### Adding a New Command

1. **Define command** in `package.json`:
   ```json
   {
     "command": "mermaidChart.yourCommand",
     "title": "MermaidChart: Your Command"
   }
   ```

2. **Register command** in `src/extension.ts`:
   ```typescript
   context.subscriptions.push(
     vscode.commands.registerCommand('mermaidChart.yourCommand', async () => {
       // Command implementation
     })
   );
   ```

3. **Add keyboard shortcut** (optional) in `package.json` under `keybindings`

### Modifying the Webview UI

The webview uses Svelte for reactive UI components:

1. Edit files in `webview/src/`
2. Rebuild webview: `cd webview && pnpm build`
3. Or use watch mode: `cd webview && pnpm dev`
4. Reload the extension to see changes

### AI Features

AI-powered features integrate with GitHub Copilot:

- Located in `src/commercial/ai/`
- Uses `@vscode/prompt-tsx` for LLM interactions
- Delegates to `@mermaid-chart/vscode-utils` for AI handling
- See `src/commercial/ai/chatParticipant.ts` for entry point

## Getting Help

- **Issues**: Check existing issues or open a new one
- **Discussions**: Use GitHub Discussions for questions
- **Documentation**: Refer to [VS Code Extension API](https://code.visualstudio.com/api)
- **Mermaid Docs**: [mermaid.js.org](https://mermaid.js.org/)

## License

By contributing, you agree that your contributions will be licensed under the same license as the project.

---

Thank you for contributing to making Mermaid Chart the best diagramming experience in VS Code!
