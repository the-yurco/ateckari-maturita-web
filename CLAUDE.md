# CLAUDE.md - AI Assistant Guide for Ateckari Maturita Web

## Project Overview

**Project Name:** Ateckari Maturita Web (cinematic-score-web)
**Purpose:** A web application for storing and organizing study notes for Slovak students preparing for their maturita (high school graduation) exams.
**Language:** Slovak (UI text), English (code/documentation)

## Technology Stack

### Core Technologies
- **Framework:** Vue 3.2.13 (Composition API available)
- **Language:** TypeScript 4.5.5 with strict mode enabled
- **Build Tool:** Vue CLI 5.0
- **State Management:** Vuex 4.0
- **Routing:** Vue Router 4.0
- **Styling:** SCSS/Sass + Bootstrap 5.2.3
- **Testing:** Jest 27 with Vue Test Utils 2.0

### Development Tools
- **Linting:** ESLint 7.32 with TypeScript and Vue 3 plugins
- **Browser Targets:** Modern browsers (> 1%, last 2 versions, not dead, not IE 11)
- **Node Package Manager:** npm (package-lock.json present)

## Project Structure

```
ateckari-maturita-web/
├── public/
│   ├── index.html              # HTML entry point
│   └── favicon.ico            # Site favicon (in src/assets/)
├── src/
│   ├── assets/                # Static assets (images, fonts, etc.)
│   │   └── favicon.ico
│   ├── components/            # Reusable Vue components
│   │   └── HelloWorld.vue
│   ├── views/                 # Page-level components
│   │   ├── HomeView.vue       # Main home page
│   │   └── AboutView.vue
│   ├── router/                # Vue Router configuration
│   │   └── index.ts
│   ├── store/                 # Vuex store configuration
│   │   └── index.ts
│   ├── App.vue                # Root Vue component
│   ├── main.ts                # Application entry point
│   ├── main.scss              # Global SCSS styles (source)
│   ├── main.css               # Compiled CSS
│   ├── main.css.map           # CSS source map
│   └── shims-vue.d.ts         # TypeScript declarations for .vue files
├── tests/
│   └── unit/                  # Unit test files
│       └── example.spec.ts
├── .browserslistrc            # Browser compatibility targets
├── .eslintrc.js               # ESLint configuration
├── .gitignore                 # Git ignore rules
├── jest.config.js             # Jest test configuration
├── package.json               # Project dependencies and scripts
├── README.md                  # Project setup instructions
├── tsconfig.json              # TypeScript configuration
└── CLAUDE.md                  # This file
```

## Key File Purposes

### Entry Points
- **`src/main.ts`**: Application bootstrap, imports Bootstrap CSS/JS, styles, creates Vue app, mounts to #app
- **`public/index.html`**: HTML shell with #app mount point, sets page title "AT | Maturita"

### Configuration Files
- **`tsconfig.json`**: Strict TypeScript settings, @ alias for src/, includes ES5 target
- **`.eslintrc.js`**: Vue 3 essential rules, TypeScript recommended, console/debugger warnings in production
- **`jest.config.js`**: Uses TypeScript preset for Vue CLI
- **`.browserslistrc`**: Excludes IE 11, targets modern browsers

### Router
- **`src/router/index.ts`**: Uses HTML5 history mode, currently has one route (home at '/')
- Route definitions use `RouteRecordRaw` type from vue-router

### Store
- **`src/store/index.ts`**: Empty Vuex store scaffold with state, getters, mutations, actions, modules structure

### Components
- Place reusable components in `src/components/`
- Place page-level components in `src/views/`
- Use `@/` alias to reference `src/` directory

## Development Workflows

### Available Scripts

```bash
npm install          # Install dependencies
npm run serve        # Dev server with hot reload
npm run build        # Production build (outputs to /dist)
npm run test:unit    # Run Jest unit tests
npm run lint         # Run ESLint and auto-fix issues
```

### Development Server
- Command: `npm run serve`
- Hot module replacement enabled
- Serves on local development server

### Production Build
- Command: `npm run build`
- Output directory: `/dist` (gitignored)
- Minified and optimized for production

### Testing
- Framework: Jest with @vue/test-utils
- Test files: `tests/unit/**/*.spec.ts`
- Use `shallowMount` for component testing
- Run with: `npm run test:unit`

### Linting
- Auto-runs on pre-commit (via Vue CLI)
- Manual run: `npm run lint`
- Follows Vue 3 essential + TypeScript recommended rules
- Console/debugger allowed in development, warned in production

## Code Conventions and Patterns

### Vue Component Structure

**Single File Component Template:**
```vue
<template>
  <!-- HTML markup here -->
</template>

<script lang="ts">
import { defineComponent } from 'vue';

export default defineComponent({
  name: 'ComponentName',
  // Options API or use <script setup> for Composition API
});
</script>

<style scoped lang="scss">
/* Component-specific styles */
</style>
```

### TypeScript Conventions

1. **Strict Mode Enabled**: All TypeScript strict checks are on
2. **Path Alias**: Use `@/` to reference `src/` directory
   ```typescript
   import HelloWorld from '@/components/HelloWorld.vue';
   ```
3. **Type Safety**: Leverage TypeScript types, especially for route definitions and store
4. **Vue Shims**: `shims-vue.d.ts` provides type declarations for `.vue` files

### Styling Guidelines

1. **SCSS Preferred**: Use `lang="scss"` in style blocks
2. **Scoped Styles**: Use `scoped` attribute for component-specific styles
3. **Bootstrap Integration**: Bootstrap 5 CSS and JS imported globally in main.ts
4. **Global Styles**:
   - Source: `src/main.scss`
   - Compiled: `src/main.css` (committed to repo)
   - Import order in main.ts: Bootstrap CSS → Bootstrap JS → main.css

### Component Naming

1. **PascalCase** for component names in exports
2. **PascalCase** for component imports
3. **kebab-case** in templates (Vue convention)
4. Prefix with descriptive category if needed (e.g., `UserProfile`, `AdminDashboard`)

### Router Patterns

- Use `RouteRecordRaw` type for route definitions
- Lazy loading available with dynamic imports: `component: () => import('@/views/About.vue')`
- Current setup uses eager loading for HomeView

### Store Patterns

- Vuex store is initialized but empty
- When adding state, follow Vuex best practices:
  - State: data storage
  - Getters: computed state
  - Mutations: synchronous state changes (MUST be synchronous)
  - Actions: asynchronous operations
  - Modules: feature-based organization

### Testing Patterns

```typescript
import { shallowMount } from '@vue/test-utils';
import ComponentName from '@/components/ComponentName.vue';

describe('ComponentName.vue', () => {
  it('descriptive test name', () => {
    const wrapper = shallowMount(ComponentName, {
      props: { /* props */ }
    });
    expect(wrapper.text()).toMatch('expected text');
  });
});
```

## Git Workflow

### Branching Strategy
- Main branch: Stable production-ready code
- Feature branches: `claude/` prefix for AI-assisted development
- Current development branch: `claude/claude-md-mif8wmcf3cjoi8hf-01Lm4E5omM6XRgtQri6oRZwp`

### Commit Conventions
- Use clear, descriptive commit messages
- Follow conventional commits when possible (feat:, fix:, docs:, etc.)
- Recent examples:
  - "Update index.html"
  - "feat: update"
  - "feat: setup main branch"

### Important Git Notes
- Never commit `node_modules/`, `/dist`, or local env files
- `.DS_Store` ignored for macOS compatibility
- IDE-specific files (.idea, .vscode) are gitignored

## Important Notes for AI Assistants

### Before Making Changes

1. **Read First**: Always read files before suggesting modifications
2. **Understand Context**: Check related files (router, store) when modifying components
3. **Check Dependencies**: Review package.json for available libraries
4. **TypeScript Strict**: All code must pass strict TypeScript checks

### Code Modification Guidelines

1. **Preserve Existing Patterns**: Match the coding style of existing files
2. **Bootstrap Classes**: Leverage Bootstrap 5 utility classes when styling
3. **Language Awareness**: UI text should be in Slovak (as per App.vue)
4. **Type Safety**: Always provide proper TypeScript types
5. **SCSS Over CSS**: Use SCSS syntax for new styles
6. **Scoped Styles**: Default to scoped styles unless global styles needed

### Common Pitfalls to Avoid

1. **Don't Mix APIs**: Project uses Options API primarily; be consistent unless instructed otherwise
2. **Import Paths**: Always use `@/` alias for src imports, not relative paths like `../../`
3. **Bootstrap Conflicts**: Be aware Bootstrap is loaded globally; check for class conflicts
4. **Testing**: When adding new components, consider adding corresponding tests
5. **Router Config**: Remember to add new routes to `src/router/index.ts`
6. **Store Modules**: When adding Vuex state, consider using modules for organization

### Security Considerations

1. No sensitive data should be committed (enforced by .gitignore for .env files)
2. External links should use `rel="noopener"` (already present in HelloWorld.vue)
3. XSS prevention: Vue's template syntax provides auto-escaping

### Performance Best Practices

1. Consider lazy loading for route components as app grows
2. Use `scoped` styles to avoid global CSS bloat
3. Keep bundle size in check (Bootstrap already adds significant weight)
4. Use Vue Devtools for performance profiling during development

## Current State (as of latest commit)

- **Branch**: `claude/claude-md-mif8wmcf3cjoi8hf-01Lm4E5omM6XRgtQri6oRZwp`
- **Status**: Clean working directory
- **Latest Commit**: "Update index.html" (5e3c3bc)
- **Application State**:
  - Basic Vue 3 + TypeScript setup complete
  - Bootstrap 5 integrated
  - Single route (home) configured
  - Empty Vuex store scaffold
  - Example component and test present
  - Localized UI text (Slovak) in App.vue

## Future Development Considerations

When extending this application, consider:

1. **Content Management**: Implement structure for organizing maturita notes by subject
2. **Navigation**: Expand router with subject-specific routes
3. **State Management**: Utilize Vuex store for managing notes/subjects state
4. **Authentication**: May need user accounts for personalized notes
5. **Data Persistence**: Consider backend integration or localStorage for note storage
6. **Rich Text Editing**: May need editor component for note-taking
7. **Search/Filter**: Implement search functionality for notes
8. **Responsive Design**: Ensure mobile-friendly layout (Bootstrap grid already available)

## Questions for AI Assistants to Ask

Before implementing features, consider asking:

1. Should new routes use lazy loading?
2. Does this feature need Vuex state or can it be component-local?
3. Should UI text be in Slovak or English?
4. Is this a view (page) or a reusable component?
5. Do we need unit tests for this component?
6. Should styles be scoped or global?
7. Does this need to integrate with Bootstrap components?

## Useful Commands Reference

```bash
# Install new dependency
npm install <package-name>

# Install dev dependency
npm install --save-dev <package-name>

# Run dev server with specific port
npm run serve -- --port 8081

# Run specific test file
npm run test:unit -- example.spec.ts

# Build and check bundle size
npm run build -- --report

# Fix lint errors automatically
npm run lint -- --fix
```

## Additional Resources

- [Vue 3 Documentation](https://v3.vuejs.org/)
- [TypeScript Documentation](https://www.typescriptlang.org/)
- [Vue Router Documentation](https://router.vuejs.org/)
- [Vuex Documentation](https://vuex.vuejs.org/)
- [Bootstrap 5 Documentation](https://getbootstrap.com/docs/5.2/)
- [Vue CLI Documentation](https://cli.vuejs.org/)
- [Jest Documentation](https://jestjs.io/)

---

**Last Updated**: 2025-11-26
**Maintainer**: AI Assistant (Claude)
**Project Version**: 0.1.0
