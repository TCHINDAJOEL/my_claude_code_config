# Laravel Coding Style Rules

## PHP Standards

- Follow PSR-12 coding standard
- Use PHP 8.1+ features (enums, readonly, named arguments)
- Strict types declaration in all files
- Type hints on all method parameters and returns

```php
<?php

declare(strict_types=1);

namespace App\Services;

readonly class CreateUserDTO
{
    public function __construct(
        public string $name,
        public string $email,
        public string $password,
    ) {}
}
```

## Naming Conventions

### Classes
- PascalCase for class names
- Singular for models: `User`, `Post`, `Comment`
- Descriptive suffixes: `UserService`, `PostRepository`, `StorePostRequest`

### Methods
- camelCase for methods
- Verbs for actions: `create()`, `update()`, `delete()`
- Boolean methods: `isPublished()`, `hasPermission()`, `canEdit()`
- Getters without `get` prefix in accessors

### Variables
- camelCase for variables
- Descriptive names: `$publishedPosts`, `$userEmail`
- No abbreviations: `$user` not `$u`, `$category` not `$cat`

### Database
- snake_case for tables and columns
- Plural for table names: `users`, `posts`, `categories`
- Foreign keys: `user_id`, `category_id`

## File Organization

### Controllers
```php
class PostController extends Controller
{
    // Constructor with DI
    public function __construct(private PostService $postService) {}

    // Standard REST methods in order:
    public function index() {}
    public function store() {}
    public function show() {}
    public function update() {}
    public function destroy() {}

    // Custom actions after REST methods
    public function publish() {}
}
```

### Models
```php
class Post extends Model
{
    // 1. Traits
    use HasFactory, SoftDeletes;

    // 2. Properties ($fillable, $casts, etc.)
    protected $fillable = [...];
    protected $casts = [...];

    // 3. Relationships
    public function user(): BelongsTo {}
    public function comments(): HasMany {}

    // 4. Scopes
    public function scopePublished(Builder $query): Builder {}

    // 5. Accessors/Mutators
    protected function title(): Attribute {}

    // 6. Business methods
    public function publish(): void {}
}
```

## Eloquent Best Practices

### Always Use
```php
// Type hints on relationships
public function user(): BelongsTo
{
    return $this->belongsTo(User::class);
}

// Eager loading
Post::with(['user', 'comments'])->get();

// Scopes for reusable queries
$posts = Post::published()->recent()->get();

// Chunking for large datasets
Post::chunk(100, fn ($posts) => ...);
```

### Never Use
```php
// Model::all() without limits
$posts = Post::all(); // BAD

// Lazy loading in loops (N+1)
foreach ($posts as $post) {
    $post->user->name; // BAD
}

// $guarded = []
protected $guarded = []; // NEVER
```

## Collections

```php
// Prefer collection methods over loops
$names = $users->pluck('name');
$admins = $users->filter(fn ($u) => $u->isAdmin());
$grouped = $posts->groupBy('category_id');

// Chain methods fluently
$result = $users
    ->filter(fn ($u) => $u->isActive())
    ->map(fn ($u) => $u->name)
    ->sort()
    ->values();
```

## Error Handling

```php
// Custom exceptions for business logic
throw new PostAlreadyPublishedException();

// Specific catches
try {
    $this->service->process();
} catch (ValidationException $e) {
    // Handle validation
} catch (AuthorizationException $e) {
    // Handle auth
}

// Never catch generic Exception silently
try {
    // ...
} catch (Exception $e) {
    // BAD - silent fail
}
```

## Comments & Documentation

```php
// PHPDoc for public APIs
/**
 * Create a new post for the given user.
 *
 * @throws PostLimitExceededException
 */
public function create(User $user, array $data): Post

// Inline comments for complex logic only
// Calculate read time based on average reading speed (200 wpm)
$readTime = ceil(str_word_count($content) / 200);

// NO obvious comments
$user->save(); // Save the user <- UNNECESSARY
```

## Code Quality

### Maximum Sizes
- Controller methods: 20 lines
- Service methods: 50 lines
- Files: 400 lines
- Classes: 300 lines
- Nesting depth: 3 levels

### Avoid
- `dd()`, `dump()`, `var_dump()` in committed code
- `print_r()`, `echo` for debugging
- Magic numbers without constants
- Hardcoded strings that should be config/lang

### Prefer
- Early returns over nested conditions
- Named arguments for clarity
- Null coalescing over ternary
- Match expressions over switch

```php
// Early return
public function process(Post $post): void
{
    if ($post->isPublished()) {
        return;
    }

    // Main logic here
}

// Named arguments
User::create(
    name: $data['name'],
    email: $data['email'],
);

// Match expression
$label = match ($status) {
    PostStatus::Draft => 'Draft',
    PostStatus::Published => 'Published',
    default => 'Unknown',
};
```
