# Laravel Architecture Rules

## MVC+ Architecture

### Controller Rules
- Controllers MUST be thin - no business logic
- Controllers handle HTTP concerns only (request/response)
- Use Form Requests for validation
- Use API Resources for response transformation
- Inject services via constructor
- One resource per controller (RESTful)

```php
// GOOD - Thin controller
public function store(StorePostRequest $request, PostService $service)
{
    $post = $service->create($request->user(), $request->validated());
    return new PostResource($post);
}

// BAD - Fat controller
public function store(Request $request)
{
    $validated = $request->validate([...]);
    $slug = Str::slug($validated['title']);
    $post = Post::create([...]);
    Mail::to($post->user)->send(new PostCreated($post));
    event(new PostPublished($post));
    return response()->json($post);
}
```

### Service Layer Rules
- Business logic MUST be in Service classes
- Services are injected into controllers
- Services may use Repositories for data access
- Services handle transactions when needed
- One service per domain concept

```php
class PostService
{
    public function __construct(
        private PostRepository $posts,
        private SlugGenerator $slugs
    ) {}

    public function create(User $user, array $data): Post
    {
        return DB::transaction(function () use ($user, $data) {
            $post = $this->posts->create([
                'user_id' => $user->id,
                'slug' => $this->slugs->generate($data['title']),
                ...$data,
            ]);

            event(new PostCreated($post));

            return $post;
        });
    }
}
```

### Repository Pattern (Optional)
- Use for complex queries or when testing requires mocking
- Repository abstracts data access
- Bind interface to implementation in ServiceProvider
- Skip for simple CRUD operations

### Form Request Rules
- ALL validation MUST be in Form Requests
- Authorization can be in Form Request or Policy
- Use `validated()` method, never `all()`
- Define custom messages when helpful

### API Resource Rules
- ALL API responses MUST use Resources
- Never return Eloquent models directly
- Use conditional loading with `whenLoaded()`
- Include permissions when relevant

## File Organization

```
app/
├── Http/
│   ├── Controllers/
│   │   └── Api/
│   │       └── V1/          # Versioned API controllers
│   ├── Requests/            # Form Requests (by resource)
│   │   └── Post/
│   │       ├── StorePostRequest.php
│   │       └── UpdatePostRequest.php
│   └── Resources/           # API Resources
├── Services/                # Business logic
├── Repositories/            # Data access (optional)
├── Models/                  # Eloquent models
├── Policies/                # Authorization
├── Events/                  # Domain events
├── Listeners/               # Event handlers
├── Jobs/                    # Queue jobs
└── Enums/                   # PHP 8.1+ enums
```

## Dependency Injection
- ALWAYS use constructor injection
- NEVER use facades in services (inject dependencies)
- Register bindings in ServiceProviders
- Use interfaces for swappable implementations

## Naming Conventions
- Controllers: `{Resource}Controller` (singular)
- Services: `{Resource}Service`
- Repositories: `{Resource}Repository`
- Form Requests: `Store{Resource}Request`, `Update{Resource}Request`
- Resources: `{Resource}Resource`, `{Resource}Collection`
- Policies: `{Resource}Policy`
- Events: Past tense (`PostCreated`, `UserRegistered`)
- Listeners: Present tense verb (`SendWelcomeEmail`, `UpdateSearchIndex`)
