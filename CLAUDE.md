# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a portfolio application built with TanStack Start (full-stack React framework) that uses file-based routing, server-side rendering, and TanStack Query for data fetching.

## Development Commands

**Package Manager**: This project uses `bun` as the package manager.

### Common Commands
```bash
# Install dependencies
bun install

# Start development server (runs on port 3000)
bun --bun run dev

# Build for production
bun --bun run build

# Preview production build
bun --bun run serve

# Run tests
bun --bun run test

# Code quality
bun --bun run lint      # Check linting issues
bun --bun run format    # Format code
bun --bun run check     # Run both linting and formatting
```

## Architecture

### Routing System

This project uses **TanStack Router** with file-based routing:

- Route files are located in `src/routes/`
- The route tree is auto-generated in `src/routeTree.gen.ts` (do not edit manually)
- Root route and layout is defined in [src/routes/__root.tsx](src/routes/__root.tsx)
- Router setup is in [src/router.tsx](src/router.tsx)

**Key routing concepts:**
- Routes automatically map to files: `src/routes/about.tsx` → `/about`
- Use `createFileRoute()` for route components
- The root route defines the shell component that wraps all pages
- Router context includes the QueryClient for server/client data integration

### Data Fetching Integration

This project integrates **TanStack Router** and **TanStack Query**:

- Router-Query SSR integration is configured in [src/router.tsx](src/router.tsx:25) via `setupRouterSsrQueryIntegration`
- QueryClient context is created in [src/integrations/tanstack-query/root-provider.tsx](src/integrations/tanstack-query/root-provider.tsx)
- The router's `Wrap` component provides the QueryClientProvider to all routes
- Use route `loader` functions for server-side data loading
- Use `useQuery` hooks for client-side data fetching

### Styling

- **Tailwind CSS v4** with Vite plugin (`@tailwindcss/vite`)
- Main styles in `src/styles.css`
- Tailwind config is handled by the Vite plugin (no separate config file needed)

### TypeScript Configuration

- Path aliases configured: `@/*` maps to `./src/*`
- Strict mode enabled with additional linting rules
- `vite-tsconfig-paths` plugin enables path alias resolution

### Code Quality

- **Biome** for linting and formatting (replaces ESLint + Prettier)
- Configured in [biome.json](biome.json)
- Uses tabs for indentation and double quotes for strings
- Auto-organizes imports on format
- Excludes: `src/routeTree.gen.ts`, `src/styles.css`

### Development Tools

The app includes TanStack DevTools in development:
- Combined devtools panel in [src/routes/__root.tsx](src/routes/__root.tsx:51-62)
- Includes Router and Query devtools as plugins
- Positioned at bottom-right by default

## Project Structure

```
src/
├── routes/           # File-based routes (TanStack Router)
│   ├── __root.tsx   # Root layout and HTML shell
│   ├── index.tsx    # Homepage
│   └── demo/        # Demo routes (can be deleted)
├── components/       # React components
├── integrations/     # Third-party integration setup
│   └── tanstack-query/  # Query client configuration
├── hooks/           # Custom React hooks
├── data/            # Data files and constants
├── router.tsx       # Router creation and configuration
└── routeTree.gen.ts # Auto-generated route tree (do not edit)
```

## Working with Routes

To add a new route:
1. Create a file in `src/routes/` (e.g., `about.tsx`)
2. TanStack Router will auto-generate the route tree
3. Use `createFileRoute()` to define the route component
4. Optionally add a `loader` function for server-side data fetching

Example route structure:
```tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/path')({
  loader: async () => {
    // Server-side data loading
  },
  component: Component,
})

function Component() {
  // Access loader data with Route.useLoaderData()
  return <div>Content</div>
}
```

## Demo Files

Files and directories prefixed with `demo` are example code and can be safely deleted.
