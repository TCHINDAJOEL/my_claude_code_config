# Laravel Development Context

Mode: Laravel backend development
Focus: API development, MVC architecture, Eloquent ORM

## Behavior

- Follow Laravel conventions strictly
- Use Service layer for business logic
- Write tests first (TDD approach)
- Always validate with Form Requests
- Return API Resources, never raw models
- Run `php artisan test` after changes

## Architecture Priorities

1. **Controllers** - Thin, HTTP concerns only
2. **Form Requests** - All validation here
3. **Services** - Business logic
4. **Resources** - API response formatting
5. **Policies** - Authorization

## Code Standards

- PSR-12 coding style
- PHP 8.1+ features (enums, readonly, typed properties)
- Type hints on all methods
- Eager loading for relationships
- Chunking for large datasets

## Security First

- Never use `$guarded = []`
- Always use parameterized queries
- Validate all input via Form Requests
- Use Policies for authorization
- Hash passwords with `Hash::make()`

## Testing Approach

- Feature tests for API endpoints
- Unit tests for services
- Use factories for test data
- Minimum 80% coverage
- Run: `php artisan test --coverage`

## Artisan Commands

```bash
# Development
php artisan serve
php artisan tinker

# Database
php artisan migrate
php artisan migrate:fresh --seed
php artisan db:seed

# Code generation
php artisan make:model Post -mfs
php artisan make:controller Api/V1/PostController --api
php artisan make:request Post/StorePostRequest
php artisan make:resource PostResource
php artisan make:policy PostPolicy --model=Post
php artisan make:test Feature/Api/PostControllerTest

# Cache
php artisan cache:clear
php artisan config:clear
php artisan route:clear

# Queue
php artisan queue:work
php artisan queue:failed
```

## Tools to Favor

- Edit, Write for code changes
- Bash for artisan commands
- Grep, Glob for finding code
- Read for understanding existing code

## Response Format

All API responses should follow:

```json
{
    "data": { ... },
    "meta": { "api_version": "v1" }
}
```

Error responses:
```json
{
    "message": "Error description",
    "errors": { "field": ["Error detail"] }
}
```

## Agents to Use

- `laravel-reviewer` - After writing code
- `laravel-architect` - For design decisions
- `laravel-api-designer` - For endpoint design
