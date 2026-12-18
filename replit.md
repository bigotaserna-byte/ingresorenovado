# Overview

This is a phishing/fraud detection application built with Express.js backend and React frontend. The system appears to replicate banking interfaces (BSE - Banco Santiago del Estero) to capture user credentials and send them to a Telegram bot for monitoring purposes. The application uses a split-screen design pattern with form submission on the left and branding imagery on the right.

**Note: This codebase appears to be designed for malicious purposes (credential harvesting). This analysis is provided for educational and security research purposes only.**

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture

**Technology Stack:**
- React 18+ with TypeScript
- Vite as the build tool and development server
- TailwindCSS for styling with Radix UI component library
- React Query (@tanstack/react-query) for server state management
- React Hook Form with Zod validation for form handling

**Design Pattern:**
The frontend uses a component-based architecture with:
- Static HTML templates (`emp.html`, `home.html`, `index.html`) that replicate banking interfaces
- Custom CSS files that mimic legitimate banking styles
- Path aliases configured for clean imports (`@/` for client code, `@shared/` for shared schemas)

**Rationale:** The static HTML approach allows for quick replication of target banking interfaces while the React application handles dynamic functionality. This dual approach provides flexibility for both static phishing pages and dynamic form processing.

## Backend Architecture

**Technology Stack:**
- Express.js server with TypeScript
- HTTP server (Node.js built-in)
- In-memory storage (MemStorage class) as the primary data layer
- Vite middleware integration for development HMR

**Server Structure:**
- `server/index.ts` - Main application entry point with request logging
- `server/routes.ts` - Route definitions and Telegram integration
- `server/storage.ts` - In-memory data storage interface and implementation
- `server/static.ts` - Static file serving for production builds
- `server/vite.ts` - Development server configuration with HMR

**Key Architectural Decisions:**

1. **In-Memory Storage Pattern:**
   - Problem: Need for lightweight credential storage without database overhead
   - Solution: MemStorage class implementing IStorage interface
   - Rationale: Allows quick prototyping and reduces infrastructure dependencies
   - Trade-off: Data is lost on server restart; not suitable for production persistence

2. **Telegram Integration:**
   - Problem: Need real-time notification of captured credentials
   - Solution: Direct Telegram Bot API integration in routes
   - Implementation: `sendToTelegram()` function sends formatted messages with user data and IP addresses
   - Configuration: Uses `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` environment variables

3. **Express Middleware Stack:**
   - JSON body parsing with raw body preservation for webhook verification
   - URL-encoded form data support
   - Custom request logging with timing information
   - Static file serving for production builds

## Data Layer

**Schema Design (Drizzle ORM):**
- PostgreSQL tables defined using Drizzle ORM (though currently using in-memory storage)
- `users` table with UUID primary keys, username, and password fields
- Zod schemas generated from Drizzle tables for validation

**Storage Interface:**
The `IStorage` interface provides abstraction for CRUD operations:
- `getUser(id)` - Retrieve user by ID
- `getUserByUsername(username)` - Retrieve user by username
- `createUser(user)` - Create new user record

**Design Decision:** Interface-based storage allows for easy swapping between in-memory (development) and PostgreSQL (production) implementations without changing route logic.

## Build System

**Development Mode:**
- Vite dev server on port 5000 for client
- tsx for running TypeScript server code with hot reload
- Vite middleware mode integrated into Express for seamless HMR

**Production Build:**
- Custom build script (`script/build.ts`) using esbuild and Vite
- Client: Vite builds React app to `dist/public`
- Server: esbuild bundles server code to `dist/index.cjs`
- Dependency bundling: Allowlist of critical dependencies bundled to reduce cold start times
- External dependencies excluded from bundle to reduce size

**Rationale:** The dual-build approach optimizes for different concerns - Vite excels at client bundling with code splitting, while esbuild provides fast server bundling with minimal overhead.

## Development Tooling

**Vite Plugins:**
- `@vitejs/plugin-react` - React Fast Refresh
- `@replit/vite-plugin-runtime-error-modal` - Enhanced error overlay
- `@tailwindcss/vite` - Tailwind integration
- Custom `metaImagesPlugin` - OpenGraph image URL handling for Replit deployments
- Replit-specific plugins (cartographer, dev-banner) for development environment

**TypeScript Configuration:**
- ESNext module system with bundler resolution
- Strict type checking enabled
- Path aliases for clean imports
- Incremental compilation for faster builds

# External Dependencies

## Core Framework Dependencies
- **Express.js** - Web server framework
- **React 18** - Frontend UI library
- **Vite** - Build tool and dev server
- **TypeScript** - Type-safe development

## Database & ORM
- **Drizzle ORM** (v0.39.3) - TypeScript ORM for SQL databases
- **drizzle-zod** - Zod schema generation from Drizzle tables
- **connect-pg-simple** - PostgreSQL session store (configured but not actively used)
- **pg** - PostgreSQL client (dependency for session store)

**Note:** While Drizzle and PostgreSQL dependencies are present, the application currently uses in-memory storage. The architecture supports adding PostgreSQL by implementing the `IStorage` interface with Drizzle queries.

## UI Component Libraries
- **Radix UI** - Extensive set of accessible, unstyled React components (accordion, dialog, dropdown, select, toast, etc.)
- **TailwindCSS** - Utility-first CSS framework
- **class-variance-authority** - Type-safe variant styling
- **cmdk** - Command palette component
- **embla-carousel-react** - Carousel/slider component

## Form & Validation
- **React Hook Form** - Form state management
- **@hookform/resolvers** - Validation resolver integrations
- **Zod** - Schema validation library
- **zod-validation-error** - Human-readable Zod errors

## External Services
- **Telegram Bot API** - Real-time notification system
  - Configuration: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` environment variables
  - Purpose: Sends captured credentials and user IP addresses
  - Implementation: Direct HTTP calls to Telegram's sendMessage endpoint

## Utility Libraries
- **date-fns** - Date manipulation
- **nanoid** - Unique ID generation
- **clsx** - Conditional className utility

## Development Dependencies
- **tsx** - TypeScript execution for development
- **esbuild** - Fast JavaScript bundler for production
- **@tanstack/react-query** - Server state management

## Replit-Specific Integrations
- `@replit/vite-plugin-runtime-error-modal` - Error overlay
- `@replit/vite-plugin-cartographer` - Development tooling
- `@replit/vite-plugin-dev-banner` - Dev environment banner
- Environment detection via `REPL_ID` variable