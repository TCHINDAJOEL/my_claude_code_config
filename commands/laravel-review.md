---
description: Review Laravel code for best practices, security, performance, and architecture compliance. Uses laravel-reviewer agent.
---

# Laravel Code Review Command

This command performs comprehensive code review for Laravel applications.

## What This Command Does

1. **Analyze changes**: Review git diff for modified files
2. **Check patterns**: Verify Laravel best practices
3. **Security audit**: Identify vulnerabilities
4. **Performance review**: Find N+1 queries, missing indexes
5. **Provide fixes**: Suggest concrete improvements

## When to Use

Use `/laravel-review` when:
- After implementing new features
- Before creating pull requests
- After refactoring code
- When unsure about implementation quality
- Periodic codebase health checks

## Review Checklist

### Architecture (CRITICAL)
- [ ] Controllers are thin (no business logic)
- [ ] Business logic in Services
- [ ] Form Requests for validation
- [ ] API Resources for responses
- [ ] Proper use of Eloquent relationships

### Security (CRITICAL)
- [ ] Mass assignment protection (`$fillable`)
- [ ] No SQL injection (parameterized queries)
- [ ] XSS prevention (Blade escaping)
- [ ] CSRF protection
- [ ] Authorization via Policies
- [ ] Input validation

### Eloquent (HIGH)
- [ ] Eager loading used (`with()`)
- [ ] Proper scopes for queries
- [ ] No `Model::all()` without limits
- [ ] Indexes on foreign keys
- [ ] Soft deletes where appropriate

### Code Quality (MEDIUM)
- [ ] PSR-12 standards
- [ ] Type hints and return types
- [ ] DRY - no duplication
- [ ] Single Responsibility
- [ ] No `dd()` or `dump()`

## Example Review Output

```
## Code Review Results

### CRITICAL Issues

[CRITICAL] N+1 Query Problem
File: app/Http/Controllers/Api/V1/PostController.php:25
Issue: Posts loaded without eager loading
```php
// Current (N+1)
$posts = Post::all();
foreach ($posts as $post) {
    echo $post->user->name; // N queries
}

// Fixed
$posts = Post::with('user')->get();
```

[CRITICAL] Mass Assignment Vulnerability
File: app/Models/User.php:15
Issue: Using $guarded = [] allows all fields
```php
// Vulnerable
protected $guarded = [];

// Secure
protected $fillable = ['name', 'email', 'password'];
```

### HIGH Priority

[HIGH] Business Logic in Controller
File: app/Http/Controllers/Api/V1/UserController.php:30-55
Issue: Registration logic should be in UserService
```php
// Current - 25 lines of logic in controller
public function store(Request $request)
{
    $validated = $request->validate([...]);
    $user = User::create([...]);
    Mail::to($user)->send(new WelcomeMail());
    event(new UserRegistered($user));
    // ... more logic
}

// Recommended - delegate to service
public function store(StoreUserRequest $request, UserService $service)
{
    $user = $service->register($request->validated());
    return new UserResource($user);
}
```

[HIGH] Missing Form Request
File: app/Http/Controllers/Api/V1/PostController.php:40
Issue: Validation in controller instead of Form Request
```php
// Current
public function store(Request $request)
{
    $request->validate([...]);
}

// Use Form Request
public function store(StorePostRequest $request)
{
    // Validation automatic
}
```

### MEDIUM Priority

[MEDIUM] Missing Type Hints
File: app/Services/PostService.php:15
```php
// Current
public function create($user, $data)

// With types
public function create(User $user, array $data): Post
```

[MEDIUM] Hardcoded Values
File: app/Services/PostService.php:42
```php
// Current
$posts = Post::paginate(15);

// Use config or constant
$posts = Post::paginate(config('app.pagination.per_page', 15));
```

### Summary

| Priority | Count |
|----------|-------|
| CRITICAL | 2 |
| HIGH | 2 |
| MEDIUM | 2 |

**Recommendation**: ❌ Block - Fix CRITICAL issues before merging
```

## Security Checks

### SQL Injection
```php
// VULNERABLE
DB::select("SELECT * FROM users WHERE id = $id");

// SAFE
DB::select("SELECT * FROM users WHERE id = ?", [$id]);
User::where('id', $id)->first();
```

### XSS Prevention
```php
// VULNERABLE - Raw output
{!! $user->bio !!}

// SAFE - Escaped output
{{ $user->bio }}

// When HTML is needed - sanitize first
{!! clean($user->bio) !!}
```

### Mass Assignment
```php
// VULNERABLE
User::create($request->all());

// SAFE
User::create($request->validated());
User::create($request->only(['name', 'email']));
```

### Authorization
```php
// Missing authorization
public function update(Request $request, Post $post)
{
    $post->update($request->validated());
}

// With authorization
public function update(UpdatePostRequest $request, Post $post)
{
    $this->authorize('update', $post);
    $post->update($request->validated());
}
```

## Performance Checks

### N+1 Queries
```php
// Problem: N+1 queries
$posts = Post::all();
@foreach($posts as $post)
    {{ $post->user->name }}
@endforeach

// Solution: Eager loading
$posts = Post::with('user')->get();
```

### Missing Indexes
```php
// If you query by status frequently
Post::where('status', 'published')->get();

// Add index in migration
$table->index('status');
```

### Pagination
```php
// Bad: Loading all records
$users = User::all();

// Good: Paginate
$users = User::paginate(15);

// Good: Cursor pagination for large datasets
$users = User::cursorPaginate(15);
```

## Approval Criteria

- ✅ **Approve**: No CRITICAL or HIGH issues
- ⚠️ **Warning**: MEDIUM issues only
- ❌ **Block**: CRITICAL or HIGH issues found

## Related Commands

- `/laravel-test` - Write tests for issues found
- `/laravel-migrate` - Fix database issues
- `/code-review` - General code review

## Related Agents

- `agents/laravel-reviewer.md`
- `agents/security-reviewer.md`
