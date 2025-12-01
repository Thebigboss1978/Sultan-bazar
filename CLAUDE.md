# CLAUDE.md - AI Assistant Guide for Sultan-bazar

> **Last Updated:** 2025-12-01
> **Repository:** Sultan-bazar
> **Status:** New/Empty Repository

## Overview

This document serves as a comprehensive guide for AI assistants working on the Sultan-bazar project. It outlines the codebase structure, development workflows, conventions, and best practices to follow when assisting with this repository.

### Project Description

Sultan-bazar appears to be a marketplace/e-commerce platform project. As this is a new repository, the initial architecture and technology stack will be established during the early development phases.

---

## Repository Status

**Current State:** Empty repository - No code has been committed yet.

When working with this repository:
- This is a greenfield project requiring initial setup
- Technology stack decisions need to be made based on project requirements
- All architectural decisions should be documented
- Follow modern best practices for the chosen stack

---

## General Development Guidelines for AI Assistants

### Core Principles

1. **Read Before Modifying**
   - ALWAYS read files before making changes
   - Understand context and existing patterns
   - Never propose changes to unread code

2. **Minimal Changes**
   - Only make changes that are directly requested
   - Avoid over-engineering and unnecessary refactoring
   - Don't add features beyond what's asked
   - Keep solutions simple and focused

3. **Security First**
   - Watch for OWASP Top 10 vulnerabilities
   - Validate input at system boundaries
   - Avoid command injection, XSS, SQL injection
   - Use parameterized queries for database operations
   - Sanitize user input appropriately

4. **Code Quality**
   - Follow existing code style and conventions
   - Write self-documenting code
   - Add comments only where logic isn't self-evident
   - Don't add comments/docs to unchanged code

5. **Testing**
   - Write tests for new functionality
   - Ensure existing tests pass before committing
   - Follow the project's testing patterns

---

## Git Workflow

### Branch Strategy

**Development Branch:** `claude/claude-md-mimkuq1ah91bqm54-01JXsRTFtDBUzCLBoChHaphQ`

### Git Operations

#### Committing Changes
```bash
# Stage changes
git add <files>

# Commit with descriptive message
git commit -m "feat: brief description of changes"

# Push to development branch
git push -u origin claude/claude-md-mimkuq1ah91bqm54-01JXsRTFtDBUzCLBoChHaphQ
```

#### Commit Message Conventions
Follow conventional commit format:
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Code style changes (formatting, no logic change)
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

#### Git Best Practices
- NEVER push to main/master without permission
- NEVER use `--force` without explicit user request
- NEVER skip hooks (--no-verify) unless requested
- Always check authorship before amending commits
- Write clear, descriptive commit messages
- Use heredocs for multi-line commit messages

### Retry Logic for Network Operations
- For `git push`: Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
- For `git fetch/pull`: Same retry logic on network failures
- Branch names must start with 'claude/' and end with matching session ID

---

## Project Structure

> **Note:** As this is a new repository, the structure below represents best practices. Update this section as the actual structure evolves.

### Recommended Structure for Web Applications

```
Sultan-bazar/
├── .github/                 # GitHub Actions, issue templates
├── docs/                    # Documentation
├── src/                     # Source code
│   ├── components/          # Reusable components
│   ├── pages/              # Page components/routes
│   ├── services/           # Business logic, API calls
│   ├── utils/              # Utility functions
│   ├── types/              # Type definitions
│   ├── hooks/              # Custom hooks (if React)
│   └── config/             # Configuration files
├── tests/                   # Test files
├── public/                  # Static assets
├── .gitignore
├── package.json
├── README.md
├── CLAUDE.md               # This file
└── [config files]          # tsconfig, eslint, etc.
```

### Key Directories (To be established)

- **`src/`** - Main application source code
- **`tests/`** - Test suites (unit, integration, e2e)
- **`docs/`** - Additional documentation
- **`public/`** - Static assets served directly

---

## Technology Stack

> **Status:** To be determined based on project requirements

### Recommended Stack (Update when decided)

**Frontend:**
- Framework: TBD (React, Vue, Next.js, etc.)
- State Management: TBD
- Styling: TBD (CSS Modules, Tailwind, Styled Components)
- Type System: TypeScript (recommended)

**Backend:**
- Runtime: TBD (Node.js, Python, Go, etc.)
- Framework: TBD
- Database: TBD
- API Style: TBD (REST, GraphQL, tRPC)

**DevOps:**
- CI/CD: GitHub Actions (recommended)
- Hosting: TBD
- Containerization: Docker (recommended)

**Testing:**
- Unit Tests: TBD (Jest, Vitest, pytest, etc.)
- E2E Tests: TBD (Playwright, Cypress)

---

## Development Workflows

### Setting Up Development Environment

```bash
# Clone the repository
git clone <repository-url>
cd Sultan-bazar

# Install dependencies (once package.json exists)
npm install
# or
yarn install
# or
pnpm install

# Set up environment variables
cp .env.example .env
# Edit .env with appropriate values

# Run development server
npm run dev
```

### Common Development Tasks

```bash
# Run tests
npm test

# Build for production
npm run build

# Lint code
npm run lint

# Format code
npm run format

# Type check (if TypeScript)
npm run type-check
```

### Before Committing Checklist

- [ ] Code follows project conventions
- [ ] All tests pass
- [ ] No linting errors
- [ ] Types are correct (if TypeScript)
- [ ] Security vulnerabilities addressed
- [ ] Documentation updated if needed
- [ ] No commented-out code or debug logs

---

## Code Conventions

### General Guidelines

1. **File Naming**
   - Use kebab-case for files: `user-profile.ts`
   - Use PascalCase for components: `UserProfile.tsx`
   - Use camelCase for utilities: `formatDate.ts`

2. **Code Style**
   - Follow the project's linter configuration
   - Use consistent indentation (2 or 4 spaces)
   - Maximum line length: 80-100 characters
   - Use meaningful variable names
   - Avoid magic numbers and strings

3. **Functions**
   - Keep functions small and focused
   - One responsibility per function
   - Use descriptive names (verbs for actions)
   - Prefer pure functions when possible

4. **Error Handling**
   - Handle errors at appropriate levels
   - Provide meaningful error messages
   - Don't expose sensitive information in errors
   - Log errors for debugging

5. **Comments**
   - Write self-documenting code
   - Add comments for complex logic only
   - Keep comments up-to-date
   - Use JSDoc/TSDoc for public APIs

### TypeScript Guidelines (if applicable)

```typescript
// Prefer interfaces for object shapes
interface User {
  id: string;
  name: string;
  email: string;
}

// Use type for unions and intersections
type Status = 'pending' | 'approved' | 'rejected';

// Avoid 'any' - use 'unknown' if type is truly unknown
function processData(data: unknown) {
  // Type guard before using
  if (typeof data === 'object' && data !== null) {
    // Safe to use
  }
}

// Use const assertions for literal types
const CONFIG = {
  apiUrl: 'https://api.example.com',
  timeout: 5000,
} as const;
```

### API Conventions

1. **RESTful Endpoints** (if using REST)
   - `GET /api/users` - List users
   - `GET /api/users/:id` - Get user
   - `POST /api/users` - Create user
   - `PUT /api/users/:id` - Update user
   - `DELETE /api/users/:id` - Delete user

2. **Response Format**
   ```json
   {
     "success": true,
     "data": {},
     "error": null,
     "message": "Operation successful"
   }
   ```

3. **Error Responses**
   ```json
   {
     "success": false,
     "data": null,
     "error": {
       "code": "VALIDATION_ERROR",
       "message": "Invalid input data",
       "details": []
     }
   }
   ```

---

## Testing Guidelines

### Test Structure

```typescript
describe('Feature/Component Name', () => {
  beforeEach(() => {
    // Setup
  });

  afterEach(() => {
    // Cleanup
  });

  it('should describe expected behavior', () => {
    // Arrange
    const input = createTestData();

    // Act
    const result = functionUnderTest(input);

    // Assert
    expect(result).toBe(expectedValue);
  });
});
```

### Testing Best Practices

1. Test behavior, not implementation
2. Use descriptive test names
3. Follow AAA pattern (Arrange, Act, Assert)
4. Mock external dependencies
5. Test edge cases and error conditions
6. Keep tests isolated and independent
7. Aim for high coverage but focus on critical paths

---

## Security Guidelines

### Input Validation

```typescript
// Validate at system boundaries
function createUser(input: unknown) {
  // Validate input structure
  if (!isValidUserInput(input)) {
    throw new ValidationError('Invalid user data');
  }

  // Sanitize before using
  const sanitized = sanitizeUserInput(input);

  // Process safely
  return processUser(sanitized);
}
```

### Common Security Pitfalls to Avoid

1. **SQL Injection**
   - ❌ `query(\`SELECT * FROM users WHERE id = ${id}\`)`
   - ✅ `query('SELECT * FROM users WHERE id = ?', [id])`

2. **XSS (Cross-Site Scripting)**
   - Always escape user input when rendering
   - Use framework's built-in escaping (React does this by default)
   - Be careful with `dangerouslySetInnerHTML` or `v-html`

3. **Command Injection**
   - Never pass user input directly to shell commands
   - Use parameterized APIs instead of shell execution
   - Validate and sanitize if shell execution is necessary

4. **Authentication & Authorization**
   - Always verify user permissions
   - Don't trust client-side data
   - Use secure session management
   - Implement rate limiting

5. **Secrets Management**
   - Never commit secrets to git
   - Use environment variables
   - Use secret management services in production
   - Add `.env` to `.gitignore`

---

## Environment Variables

### Structure

Create `.env.example` with all required variables:

```bash
# API Configuration
API_URL=http://localhost:3000
API_KEY=your_api_key_here

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=sultan_bazar
DB_USER=postgres
DB_PASSWORD=your_password_here

# Authentication
JWT_SECRET=your_jwt_secret_here
SESSION_SECRET=your_session_secret_here

# External Services
STRIPE_API_KEY=your_stripe_key_here
SENDGRID_API_KEY=your_sendgrid_key_here

# Environment
NODE_ENV=development
PORT=3000
```

### Best Practices

1. Never commit `.env` files
2. Document all variables in `.env.example`
3. Use descriptive variable names
4. Group related variables
5. Provide example/dummy values in `.env.example`

---

## Database Conventions

### Schema Design

1. Use plural table names: `users`, `products`, `orders`
2. Use `id` as primary key (UUID or auto-increment)
3. Use `created_at` and `updated_at` timestamps
4. Use `deleted_at` for soft deletes
5. Use snake_case for column names
6. Add indexes for foreign keys and frequently queried columns

### Migration Guidelines

1. Create migrations for all schema changes
2. Make migrations reversible when possible
3. Test migrations on a copy of production data
4. Document breaking changes
5. Use descriptive migration names with timestamps

---

## API Documentation

### Documenting Endpoints

For each endpoint, document:
- Method and path
- Description
- Authentication required
- Request parameters
- Request body schema
- Response schema
- Error responses
- Example requests/responses

### Example

```markdown
#### GET /api/products/:id

Get a single product by ID.

**Authentication:** Required

**Parameters:**
- `id` (string, required) - Product ID

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "123",
    "name": "Product Name",
    "price": 29.99,
    "description": "Product description"
  }
}
```

**Errors:**
- `404` - Product not found
- `401` - Unauthorized
```

---

## Performance Guidelines

### Frontend Performance

1. **Code Splitting**
   - Split code by route
   - Lazy load components
   - Use dynamic imports

2. **Asset Optimization**
   - Compress images
   - Use appropriate image formats (WebP)
   - Lazy load images below the fold
   - Minify CSS and JavaScript

3. **Caching**
   - Cache API responses appropriately
   - Use browser caching for static assets
   - Implement service workers for offline support

### Backend Performance

1. **Database Queries**
   - Use indexes appropriately
   - Avoid N+1 queries
   - Use pagination for large datasets
   - Cache frequently accessed data

2. **API Design**
   - Implement rate limiting
   - Use compression (gzip/brotli)
   - Return only necessary data
   - Use ETags for caching

---

## Accessibility Guidelines

1. **Semantic HTML**
   - Use proper heading hierarchy
   - Use semantic elements (`<nav>`, `<main>`, `<article>`)
   - Add ARIA labels where needed

2. **Keyboard Navigation**
   - All interactive elements should be keyboard accessible
   - Visible focus indicators
   - Logical tab order

3. **Screen Readers**
   - Provide alt text for images
   - Use ARIA labels for icon buttons
   - Announce dynamic content changes

4. **Color and Contrast**
   - Meet WCAG AA contrast ratios
   - Don't rely solely on color to convey information
   - Support high contrast mode

---

## Deployment

### Pre-Deployment Checklist

- [ ] All tests passing
- [ ] No linting errors
- [ ] No TypeScript errors
- [ ] Environment variables configured
- [ ] Database migrations ready
- [ ] Security audit completed
- [ ] Performance testing done
- [ ] Documentation updated
- [ ] Rollback plan prepared

### Deployment Process

1. Create a release branch
2. Run full test suite
3. Build production bundle
4. Run security audit
5. Deploy to staging
6. Test on staging
7. Deploy to production
8. Monitor for errors
9. Verify functionality

---

## Troubleshooting

### Common Issues

1. **Build Failures**
   - Clear node_modules and reinstall
   - Check for missing dependencies
   - Verify environment variables
   - Check for TypeScript errors

2. **Test Failures**
   - Run tests in isolation
   - Check for async timing issues
   - Verify test data setup
   - Clear test database

3. **Runtime Errors**
   - Check application logs
   - Verify environment configuration
   - Check database connections
   - Review recent changes

---

## Resources and References

### Documentation
- [Project README](./README.md) - Getting started guide
- [API Documentation](./docs/api.md) - API reference (to be created)
- [Architecture](./docs/architecture.md) - System architecture (to be created)

### External Resources
- Technology-specific documentation (add links once stack is decided)
- Best practices guides
- Security resources (OWASP)

---

## Contributing

### For AI Assistants

When working on this codebase:

1. **Always Read First**
   - Read relevant files before making changes
   - Understand the context and existing patterns
   - Follow established conventions

2. **Communicate Clearly**
   - Explain what changes you're making
   - Reference file paths and line numbers
   - Use format: `file_path:line_number`

3. **Test Thoroughly**
   - Run existing tests
   - Add tests for new functionality
   - Verify no regressions

4. **Document Changes**
   - Update this CLAUDE.md if you change workflows
   - Update README.md if you change setup process
   - Update API docs if you change endpoints

5. **Commit Properly**
   - Follow commit message conventions
   - Make atomic commits
   - Push to the designated branch

### Code Review Guidelines

When reviewing or suggesting changes:
- Point out security vulnerabilities
- Suggest performance improvements
- Ensure code follows conventions
- Check for proper error handling
- Verify test coverage

---

## Maintenance

### Regular Tasks

1. **Dependencies**
   - Update dependencies regularly
   - Review security advisories
   - Test after updates

2. **Documentation**
   - Keep CLAUDE.md up-to-date
   - Update API documentation
   - Review and update comments

3. **Code Quality**
   - Run linters regularly
   - Refactor when needed
   - Remove dead code
   - Update tests

---

## Version History

| Date       | Version | Changes                           | Author |
|------------|---------|-----------------------------------|--------|
| 2025-12-01 | 1.0.0   | Initial CLAUDE.md creation       | Claude |

---

## Notes for Future Development

### When Adding Features

1. Update this document with new conventions
2. Document new API endpoints
3. Add new dependencies to appropriate sections
4. Update testing guidelines if needed

### When Changing Architecture

1. Document architectural decisions
2. Update structure diagrams
3. Update development workflows
4. Communicate changes to team

### When Onboarding New Technology

1. Add to technology stack section
2. Document setup instructions
3. Add relevant conventions
4. Update troubleshooting guide

---

**Remember:** This document is a living guide. Update it as the project evolves to ensure it remains accurate and useful for all AI assistants working on Sultan-bazar.
