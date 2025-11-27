# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a NestJS-based REST API for expense tracking with JWT authentication, expense management, and report generation (PDF/Excel). Built with TypeScript, TypeORM, and PostgreSQL.

## Common Development Commands

### Running the Application
```bash
npm run start:dev          # Development mode with hot reload
npm run start:debug        # Development with debugging enabled
npm run build              # Build the project
npm run start:prod         # Run production build
```

### Testing
```bash
npm test                   # Run all unit tests
npm run test:watch         # Run tests in watch mode
npm run test:cov           # Run tests with coverage report
npm run test:e2e           # Run end-to-end tests

# Run a single test file
npm test -- user.service.spec.ts
npm test -- --testPathPattern=expense.service
```

### Code Quality
```bash
npm run lint               # Lint and auto-fix code
npm run format             # Format code with Prettier
```

### Docker
```bash
docker build -t expense-api .
docker-compose up -d       # If docker-compose.yml exists
```

## Architecture

### Module Structure
The application follows NestJS modular architecture with three main feature modules:

1. **AuthenticationModule** (`src/authentication/`)
   - Handles JWT-based authentication (register/login)
   - Provides `JwtAuthGuard` applied globally via `APP_GUARD` in `AppModule`
   - Uses `@Public()` decorator to bypass authentication on public routes
   - JWT strategy configured via environment variables (`JWT_SECRET`, `JWT_EXPIRES_IN`)

2. **UserModule** (`src/user/`)
   - Manages user entity and user-related operations
   - User passwords are hashed with bcrypt before storage

3. **ExpenseModule** (`src/expense/`)
   - CRUD operations for expenses with user ownership validation
   - Filtering and pagination support via `FilterExpenseDto`
   - Report generation in three formats: JSON, PDF (PDFKit), Excel (ExcelJS)
   - All expense queries are scoped to the authenticated user's ID

### Global Configuration
- **Global Auth Guard**: `JwtAuthGuard` is registered as `APP_GUARD` in `app.module.ts:40-43`, making all routes protected by default
- **Global Validation Pipe**: Configured in `main.ts:9-15` with `whitelist: true`, `forbidNonWhitelisted: true`, `transform: true`
- **TypeORM Synchronize**: Set to `true` in `app.module.ts:29` - database schema auto-syncs with entities (NOT for production)

### Database
- PostgreSQL with TypeORM
- Two main entities: `User` and `Expense`
- Database configuration via environment variables (`DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_DATABASE`)
- Entities are registered in `AppModule` at `app.module.ts:28`

### Authentication Flow
1. All routes are protected by `JwtAuthGuard` by default (global guard)
2. Public routes (register, login) use `@Public()` decorator from `src/authentication/decorators/public.decorator.ts`
3. JWT strategy extracts user from token and attaches to request object
4. Services use `userId` from request to ensure data isolation between users

### Report Generation
The `ExpenseService` provides three report formats:
- **JSON**: `getCategoryReport()` - Returns structured data
- **PDF**: `generateReportPdf()` - Creates PDF stream using PDFKit
- **Excel**: `generateReportExcel()` - Creates Excel buffer using ExcelJS

Reports aggregate expenses by category with totals and counts, filtered by date range.

## Testing Strategy

Unit tests are co-located with source files using `.spec.ts` suffix:
- Service layer tests: `*.service.spec.ts`
- Utility tests: `*.utils.spec.ts`
- E2E tests: `test/app.e2e-spec.ts`

Jest configuration in `package.json` sets `rootDir: "src"` and looks for `.*\.spec\.ts$` pattern.

## Environment Variables

Required variables (see `.env.example`):
- `PORT`: Application port (default: 3000)
- `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_DATABASE`: PostgreSQL connection
- `JWT_SECRET`: Secret key for JWT signing (must be changed in production)
- `JWT_EXPIRES_IN`: JWT token expiration (e.g., "24h")

## Cloud Build

The project includes `cloudbuild.yaml` for Google Cloud Build:
1. Installs dependencies with `npm ci`
2. Runs linter and tests in parallel
3. Builds Docker image
4. Pushes to Google Container Registry
5. Optional Cloud Run deployment (commented out)

## Important Notes

- **Authentication**: The `@Public()` decorator is required for any endpoint that should be accessible without authentication
- **User Isolation**: All expense queries must include `userId` to prevent cross-user data access
- **TypeORM Synchronize**: Currently set to `true` for development - disable in production and use migrations
- **Password Hashing**: User passwords are automatically hashed in the authentication service before saving
- **Swagger Documentation**: Available at `/api` endpoint when running the application
