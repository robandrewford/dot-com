# VS Code Extensions for React + Tailwind + shadcn/ui Development

Essential extensions for building websites with React, Tailwind CSS, shadcn/ui components, JSON-LD, embeddings API, and SEO optimization.

## Core React Development

### ES7+ React/Redux/React-Native snippets
- **Extension ID**: `dsznajder.es7-react-js-snippets`
- **Purpose**: React component snippets (rfc, rafce, etc.)
- **Essential for**: Fast component creation

### Auto Rename Tag
- **Extension ID**: `formulahendry.auto-rename-tag`
- **Purpose**: Automatically renames paired HTML/JSX tags
- **Essential for**: JSX editing efficiency

### Auto Close Tag
- **Extension ID**: `formulahendry.auto-close-tag`
- **Purpose**: Automatically closes HTML/JSX tags
- **Essential for**: Faster HTML/JSX writing

## Tailwind CSS Support

### Tailwind CSS IntelliSense
- **Extension ID**: `bradlc.vscode-tailwindcss`
- **Purpose**: Autocomplete, syntax highlighting, and linting for Tailwind classes
- **Essential for**: Tailwind development (MUST HAVE)

### Headwind
- **Extension ID**: `heybourn.headwind`
- **Purpose**: Sorts Tailwind classes according to recommended order
- **Essential for**: Consistent class organization

### PostCSS Language Support
- **Extension ID**: `csstools.postcss`
- **Purpose**: Syntax highlighting for PostCSS files
- **Essential for**: Tailwind configuration files

## TypeScript & JavaScript

### TypeScript Importer
- **Extension ID**: `pmneo.tsimporter`
- **Purpose**: Auto imports for TypeScript files
- **Essential for**: Automatic import management

### Auto Import - ES6, TS, JSX, TSX
- **Extension ID**: `steoates.autoimport`
- **Purpose**: Automatically imports modules
- **Essential for**: Faster development workflow

### TypeScript Organize Imports
- **Extension ID**: `aljazsim.tsconfig-paths-optimizer`
- **Purpose**: Optimizes and organizes TypeScript imports
- **Essential for**: Clean import organization

**Note**: VS Code now has excellent built-in TypeScript support including auto-imports and IntelliSense, so many third-party TypeScript extensions are less necessary than before.

## Code Quality & Formatting

### Prettier - Code formatter
- **Extension ID**: `esbenp.prettier-vscode`
- **Purpose**: Code formatting
- **Essential for**: Consistent code style

### ESLint
- **Extension ID**: `dbaeumer.vscode-eslint`
- **Purpose**: JavaScript/TypeScript linting
- **Essential for**: Code quality and error detection

### Code Spell Checker
- **Extension ID**: `streetsidesoftware.code-spell-checker`
- **Purpose**: Spelling checker for code
- **Essential for**: Content quality and documentation

## JSON-LD & SEO Support

### JSON Tools
- **Extension ID**: `eriklynd.json-tools`
- **Purpose**: JSON formatting, minifying, and validation
- **Essential for**: JSON-LD schema management

### YAML
- **Extension ID**: `redhat.vscode-yaml`
- **Purpose**: YAML language support
- **Essential for**: Configuration files and frontmatter

### XML Tools
- **Extension ID**: `dotjoshjohnson.xml`
- **Purpose**: XML formatting and validation
- **Essential for**: Sitemap generation and XML processing

## Accessibility (A11y)

### axe Accessibility Linter
- **Extension ID**: `deque-systems.vscode-axe-linter`
- **Purpose**: Real-time accessibility linting
- **Essential for**: Building accessible websites

### Web Accessibility
- **Extension ID**: `maxvanderschee.web-accessibility`
- **Purpose**: Accessibility snippets and tools
- **Essential for**: ARIA implementation and accessibility best practices

## HTML & CSS Enhancement

### HTML CSS Support
- **Extension ID**: `ecmel.vscode-html-css`
- **Purpose**: CSS class and ID completion in HTML
- **Essential for**: Better HTML/CSS integration

### CSS Peek
- **Extension ID**: `pranaygp.vscode-css-peek`
- **Purpose**: Navigate from HTML to CSS definitions
- **Essential for**: CSS debugging and navigation

## API Development & Testing

### Thunder Client
- **Extension ID**: `rangav.vscode-thunder-client`
- **Purpose**: REST API testing directly in VS Code
- **Essential for**: Testing your embeddings API and content endpoints

### REST Client
- **Extension ID**: `humao.rest-client`
- **Purpose**: Send HTTP requests and view responses
- **Essential for**: API development and testing

## Git & Version Control

### GitLens — Git supercharged
- **Extension ID**: `eamodio.gitlens`
- **Purpose**: Enhanced Git capabilities
- **Essential for**: Version control and collaboration

### Git Graph
- **Extension ID**: `mhutchie.git-graph`
- **Purpose**: Visual Git repository graph
- **Essential for**: Understanding project history

## File & Navigation Enhancement

### Path Intellisense
- **Extension ID**: `christian-kohler.path-intellisense`
- **Purpose**: Autocomplete for file paths
- **Essential for**: File imports and navigation

### Bracket Pair Colorizer 2 (or use built-in)
- **Extension ID**: `coenraads.bracket-pair-colorizer-2`
- **Purpose**: Colorizes matching brackets
- **Note**: VS Code now has this built-in, but extension offers more customization

## Content & Documentation

### Markdown All in One
- **Extension ID**: `yzhang.markdown-all-in-one`
- **Purpose**: Markdown editing support
- **Essential for**: Documentation and content creation

### markdownlint
- **Extension ID**: `davidanson.vscode-markdownlint`
- **Purpose**: Markdown linting
- **Essential for**: Consistent documentation

## Performance & Debugging

### Import Cost
- **Extension ID**: `wix.vscode-import-cost`
- **Purpose**: Shows the size of imported packages
- **Essential for**: Bundle size optimization

### Bundle Analyzer
- **Extension ID**: `webpack.webpack-bundle-analyzer`
- **Purpose**: Analyzes webpack bundles
- **Essential for**: Performance optimization

## Quick Installation

You can install multiple extensions at once using VS Code's command palette:

1. Open Command Palette (`Cmd + Shift + P`)
2. Type: `Extensions: Install Extensions`
3. Search for extension IDs and install

Or use the terminal approach:
```bash
# Install essential extensions via command line
code --install-extension bradlc.vscode-tailwindcss
code --install-extension dsznajder.es7-react-js-snippets
code --install-extension esbenp.prettier-vscode
code --install-extension dbaeumer.vscode-eslint
code --install-extension deque-systems.vscode-axe-linter
code --install-extension eriklynd.json-tools
code --install-extension rangav.vscode-thunder-client
code --install-extension pmneo.tsimporter
```

## shadcn/ui Specific Setup

For shadcn/ui, you'll also want to configure:

1. **TypeScript support** (built-in to VS Code)
2. **Tailwind CSS IntelliSense** (essential for component styling)
3. **Auto imports** for seamless component importing
4. **Path mapping** in your `tsconfig.json` for `@/components/*` imports

## Project Structure Recommendations

```
/public_html/
├── components/
│   ├── ui/           # shadcn/ui components
│   └── custom/       # Your custom components
├── lib/
│   ├── utils.ts      # shadcn utilities
│   └── seo.ts        # SEO and JSON-LD helpers
├── content/          # Content management
├── api/              # API routes (if using Next.js)
└── styles/           # Tailwind CSS files
```

This setup will give you a robust development environment for building modern, accessible, SEO-optimized React applications with excellent developer experience.