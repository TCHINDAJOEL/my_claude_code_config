# Everything Claude Code - Laravel Backend Edition

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![PHP](https://img.shields.io/badge/-PHP-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/-Laravel-FF2D20?logo=laravel&logoColor=white)

Production-ready Claude Code configurations optimized for **Laravel backend development** with MVC architecture, RESTful APIs, and best practices.

---

## Laravel-Specific Features

This configuration includes comprehensive support for Laravel development:

### Agents
- **laravel-reviewer** - Code review for Laravel best practices, security, N+1 queries
- **laravel-architect** - System design, MVC architecture, scalability planning
- **laravel-api-designer** - RESTful API design, request/response contracts

### Skills
- **laravel-patterns/** - Service layer, Repository pattern, Eloquent best practices
- **laravel-api/** - API Resources, Form Requests, authentication, rate limiting
- **laravel-testing/** - PHPUnit, Feature tests, factories, TDD workflow

### Commands
- `/laravel-test` - TDD workflow for Laravel (PHPUnit)
- `/laravel-migrate` - Database migrations with best practices
- `/laravel-review` - Code review with Laravel-specific checks
- `/laravel-api` - Generate complete RESTful API endpoints

### Rules
- **laravel-architecture** - MVC+, thin controllers, service layer
- **laravel-security** - Mass assignment, SQL injection, XSS prevention
- **laravel-coding-style** - PSR-12, PHP 8.1+ features, naming conventions

### Context
- **laravel-dev** - Development context for Laravel backend work

---

## Quick Start for Laravel Projects

```bash
# Copy Laravel-specific configs to your project
cp -r agents/laravel-*.md ~/.claude/agents/
cp -r skills/laravel-*/ ~/.claude/skills/
cp -r commands/laravel-*.md ~/.claude/commands/
cp -r rules/laravel-*.md ~/.claude/rules/
cp contexts/laravel-dev.md ~/.claude/contexts/
```

Or install as a plugin (see Installation section below).

---

## What's Inside

```
everything-claude-code/
|-- agents/
|   |-- laravel-reviewer.md      # Laravel code review
|   |-- laravel-architect.md     # Laravel architecture design
|   |-- laravel-api-designer.md  # API endpoint design
|   |-- code-reviewer.md         # General code review
|   |-- architect.md             # General architecture
|   |-- ... (other agents)
|
|-- skills/
|   |-- laravel-patterns/        # MVC, Service Layer, Repository
|   |-- laravel-api/             # RESTful API, Resources, Auth
|   |-- laravel-testing/         # PHPUnit, Feature tests, TDD
|   |-- backend-patterns/        # General backend patterns
|   |-- ... (other skills)
|
|-- commands/
|   |-- laravel-test.md          # /laravel-test - TDD for Laravel
|   |-- laravel-migrate.md       # /laravel-migrate - Migrations
|   |-- laravel-review.md        # /laravel-review - Code review
|   |-- laravel-api.md           # /laravel-api - Generate endpoints
|   |-- ... (other commands)
|
|-- rules/
|   |-- laravel-architecture.md  # MVC+, thin controllers
|   |-- laravel-security.md      # Security best practices
|   |-- laravel-coding-style.md  # PSR-12, PHP 8.1+
|   |-- security.md              # General security
|   |-- ... (other rules)
|
|-- contexts/
|   |-- laravel-dev.md           # Laravel development mode
|   |-- dev.md                   # General development mode
|   |-- review.md                # Code review mode
|
|-- hooks/                       # Trigger-based automations
|-- scripts/                     # Cross-platform utilities
|-- tests/                       # Test suite
|-- mcp-configs/                 # MCP server configurations
```

---

## Laravel Architecture

This configuration enforces the following architecture:

```
app/
├── Http/
│   ├── Controllers/
│   │   └── Api/V1/          # Thin controllers (HTTP only)
│   ├── Requests/            # Form Request validation
│   └── Resources/           # API response transformers
├── Services/                # Business logic
├── Repositories/            # Data access (optional)
├── Models/                  # Eloquent models
├── Policies/                # Authorization
├── Events/                  # Domain events
├── Listeners/               # Event handlers
├── Jobs/                    # Queue jobs
└── Enums/                   # PHP 8.1+ enums
```

### Key Principles

1. **Thin Controllers** - Controllers handle HTTP concerns only
2. **Service Layer** - Business logic in dedicated services
3. **Form Requests** - All validation in Form Request classes
4. **API Resources** - Never return Eloquent models directly
5. **Policies** - Authorization via Laravel Policies
6. **Eager Loading** - Prevent N+1 queries with `with()`

---

## Usage Examples

### Create a New API Endpoint

```
/laravel-api I need a posts endpoint with CRUD and publish action
```

This generates:
- Controller with all CRUD methods
- Form Requests for validation
- API Resource for response formatting
- Routes in api.php
- Policy for authorization
- Feature tests

### TDD Workflow

```
/laravel-test I need a service to handle user registration
```

This follows:
1. Write failing test first
2. Implement minimal code
3. Verify tests pass
4. Check coverage

### Code Review

```
/laravel-review
```

Checks for:
- N+1 query problems
- Mass assignment vulnerabilities
- Missing validation
- Fat controllers
- Security issues

---

## Installation

### Option 1: Install as Plugin (Recommended)

```bash
/plugin marketplace add affaan-m/everything-claude-code
/plugin install everything-claude-code@everything-claude-code
```

### Option 2: Manual Installation

```bash
git clone https://github.com/affaan-m/everything-claude-code.git

# Copy all configs
cp everything-claude-code/agents/*.md ~/.claude/agents/
cp everything-claude-code/rules/*.md ~/.claude/rules/
cp everything-claude-code/commands/*.md ~/.claude/commands/
cp -r everything-claude-code/skills/* ~/.claude/skills/
cp everything-claude-code/contexts/*.md ~/.claude/contexts/
```

---

## Laravel Commands Reference

| Command | Description |
|---------|-------------|
| `/laravel-test` | TDD workflow with PHPUnit |
| `/laravel-migrate` | Create migrations safely |
| `/laravel-review` | Laravel-specific code review |
| `/laravel-api` | Generate RESTful endpoints |

## Laravel Artisan Quick Reference

```bash
# Development
php artisan serve
php artisan tinker

# Database
php artisan migrate
php artisan migrate:fresh --seed

# Code Generation
php artisan make:model Post -mfs    # Model + Migration + Factory + Seeder
php artisan make:controller Api/V1/PostController --api
php artisan make:request Post/StorePostRequest
php artisan make:resource PostResource
php artisan make:policy PostPolicy --model=Post
php artisan make:test Feature/Api/PostControllerTest

# Testing
php artisan test
php artisan test --coverage
php artisan test --filter PostControllerTest
```

---

## Security Checklist

Before any commit:
- [ ] No `$guarded = []` (use explicit `$fillable`)
- [ ] No raw SQL with user input
- [ ] Validation in Form Requests
- [ ] Authorization via Policies
- [ ] No hardcoded credentials
- [ ] Rate limiting on endpoints

---

## Key Concepts

### Agents

Specialized subagents for delegation:

```markdown
---
name: laravel-reviewer
description: Laravel code review specialist
tools: ["Read", "Grep", "Glob", "Bash"]
model: opus
---

You are a senior Laravel developer...
```

### Skills

Domain knowledge and workflows:

```markdown
# Laravel Patterns

## Service Layer
- Business logic in Service classes
- Controllers are thin
- Dependency injection
```

### Rules

Always-follow guidelines:

```markdown
# Laravel Security Rules

## Mass Assignment Protection
- ALWAYS use explicit $fillable
- NEVER use $guarded = []
```

---

## Running Tests

```bash
# Plugin tests
node tests/run-all.js

# Laravel tests (in your project)
php artisan test
php artisan test --coverage --min=80
```

---

## Customization

These configs are starting points. Customize for your project:

1. Adjust coverage thresholds in rules
2. Add project-specific patterns to skills
3. Modify Form Request validation rules
4. Add custom agents for your domain

---

## License

MIT - Use freely, modify as needed.
