# CLAUDE.md - AI Assistant Guide for Lost Item Dashboard

> This document provides essential context for AI assistants working on this codebase.
> **Last Updated**: 2026-01-27

## Project Overview

**Lost Item Dashboard** is a web application designed to help users report, track, and manage lost and found items. The system enables users to submit lost item reports, browse found items, and facilitate the return of belongings to their rightful owners.

### Project Status

This is a **new project** - initial development is in progress. As the codebase evolves, this document should be updated to reflect the current state.

---

## Repository Structure

```
Lost_Item_Dashboard/
├── CLAUDE.md              # This file - AI assistant guidelines
├── README.md              # Project documentation (to be created)
├── src/                   # Source code (to be created)
│   ├── components/        # UI components
│   ├── pages/             # Page components/routes
│   ├── services/          # API services and data fetching
│   ├── utils/             # Utility functions
│   ├── hooks/             # Custom React hooks (if using React)
│   ├── types/             # TypeScript type definitions
│   └── styles/            # CSS/styling files
├── public/                # Static assets
├── tests/                 # Test files
├── docs/                  # Additional documentation
└── config/                # Configuration files
```

> **Note**: Update this structure as directories are created.

---

## Technology Stack

### Recommended Stack (to be confirmed)
- **Frontend**: React with TypeScript
- **Styling**: CSS Modules or Tailwind CSS
- **State Management**: React Context or Redux Toolkit
- **Backend**: Node.js with Express (or Next.js API routes)
- **Database**: PostgreSQL or MongoDB
- **Testing**: Jest + React Testing Library
- **Build Tool**: Vite or Next.js

### Package Manager
- Use `npm` unless otherwise specified
- Lock file: `package-lock.json`

---

## Development Commands

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Run tests
npm test

# Run tests with coverage
npm run test:coverage

# Build for production
npm run build

# Run linting
npm run lint

# Format code
npm run format
```

> **Note**: Update these commands once package.json is configured.

---

## Code Conventions

### General Principles

1. **Keep it simple** - Avoid over-engineering; implement only what's needed
2. **DRY (Don't Repeat Yourself)** - But don't abstract prematurely
3. **Readable code** - Code should be self-documenting where possible
4. **Consistent formatting** - Use Prettier with project defaults

### File Naming

- **Components**: PascalCase (e.g., `LostItemCard.tsx`)
- **Utilities/hooks**: camelCase (e.g., `useItemSearch.ts`)
- **Constants**: SCREAMING_SNAKE_CASE for values, camelCase for files
- **Test files**: `*.test.ts` or `*.spec.ts` alongside source files

### TypeScript Guidelines

- Use strict TypeScript configuration
- Prefer `interface` for object shapes, `type` for unions/intersections
- Avoid `any` - use `unknown` if type is truly unknown
- Export types from dedicated `types/` directory for shared types

### React Conventions (if applicable)

- Functional components only (no class components)
- Use custom hooks for reusable logic
- Prefer controlled components for forms
- Keep components focused and single-purpose

### CSS/Styling

- Use CSS Modules or utility-first CSS (Tailwind)
- Follow BEM naming if using traditional CSS
- Keep styles co-located with components when possible

---

## Git Workflow

### Branch Naming
- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- Claude branches: `claude/<session-id>`

### Commit Messages
Follow conventional commits format:
```
type(scope): description

[optional body]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Examples:
```
feat(items): add lost item submission form
fix(search): correct filtering by date range
docs: update CLAUDE.md with API endpoints
```

### Pull Request Guidelines
- Include clear description of changes
- Reference related issues
- Ensure all tests pass
- Request review when appropriate

---

## Testing Strategy

### Test Types
1. **Unit Tests**: Individual functions and components
2. **Integration Tests**: Component interactions and API calls
3. **E2E Tests**: Critical user flows (optional)

### Testing Principles
- Test behavior, not implementation
- Aim for meaningful coverage, not 100%
- Mock external dependencies
- Use descriptive test names

### Test File Location
- Co-locate tests with source files: `Component.tsx` + `Component.test.tsx`
- Or use `__tests__` directories for larger test suites

---

## API Design (if building backend)

### REST Endpoints Structure
```
GET    /api/items           # List all items
GET    /api/items/:id       # Get single item
POST   /api/items           # Create new item
PUT    /api/items/:id       # Update item
DELETE /api/items/:id       # Delete item
GET    /api/items/search    # Search items
```

### Response Format
```json
{
  "success": true,
  "data": { ... },
  "message": "Optional message",
  "errors": []
}
```

---

## Security Considerations

- Sanitize all user inputs
- Use parameterized queries (prevent SQL injection)
- Implement proper authentication/authorization
- Never commit secrets or credentials
- Use environment variables for configuration
- Validate file uploads (if applicable)

---

## Environment Configuration

### Environment Files
- `.env.local` - Local development (not committed)
- `.env.example` - Template with required variables (committed)

### Required Variables (example)
```env
DATABASE_URL=
API_BASE_URL=
AUTH_SECRET=
```

---

## Common Tasks for AI Assistants

### When Adding a New Feature
1. Understand requirements fully before coding
2. Check for existing patterns in the codebase
3. Create/update types first
4. Implement the feature
5. Add tests
6. Update documentation if needed

### When Fixing a Bug
1. Reproduce the bug first
2. Identify the root cause
3. Write a failing test (if possible)
4. Fix the bug
5. Verify the fix doesn't break other functionality

### When Refactoring
1. Ensure tests exist for the code being refactored
2. Make small, incremental changes
3. Run tests frequently
4. Don't change behavior while refactoring

---

## Important Reminders

- **Read before writing**: Always understand existing code before modifying
- **Don't over-engineer**: Solve the current problem, not hypothetical future ones
- **Ask when unclear**: If requirements are ambiguous, ask for clarification
- **Test your changes**: Run tests and verify functionality works
- **Keep commits focused**: One logical change per commit
- **Update this file**: As the project evolves, keep CLAUDE.md current

---

## Project-Specific Notes

### Lost Item Data Model (proposed)
```typescript
interface LostItem {
  id: string;
  title: string;
  description: string;
  category: ItemCategory;
  location: string;
  dateLost: Date;
  dateReported: Date;
  status: 'lost' | 'found' | 'returned';
  contactInfo: ContactInfo;
  images?: string[];
  reward?: number;
}
```

### Key User Flows
1. **Report Lost Item**: User submits form with item details
2. **Browse Found Items**: User searches/filters found items
3. **Claim Item**: User initiates contact to claim their item
4. **Mark as Returned**: Item status updated when returned to owner

---

## Changelog

| Date | Changes |
|------|---------|
| 2026-01-27 | Initial CLAUDE.md created - project initialized |

---

*This document should be updated as the project develops. When making significant changes to architecture, conventions, or workflows, please update the relevant sections.*
