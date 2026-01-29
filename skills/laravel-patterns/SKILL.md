---
name: laravel-patterns
description: Laravel architecture patterns, Eloquent best practices, service layer, repository pattern, and MVC implementation guidelines.
---

# Laravel Development Patterns

Essential patterns and best practices for Laravel backend development.

## Architecture Overview

### Standard MVC+ Structure

```
app/
├── Console/
│   └── Commands/           # Artisan commands
├── Exceptions/
│   └── Handler.php         # Exception handling
├── Http/
│   ├── Controllers/
│   │   ├── Controller.php
│   │   └── Api/
│   │       └── V1/         # API v1 controllers
│   ├── Middleware/
│   ├── Requests/           # Form Request validation
│   └── Resources/          # API Resources (transformers)
├── Models/                 # Eloquent models
├── Policies/               # Authorization policies
├── Providers/              # Service providers
├── Services/               # Business logic (Service Layer)
├── Repositories/           # Data access layer (optional)
├── Actions/                # Single-purpose action classes
├── DTOs/                   # Data Transfer Objects
├── Enums/                  # PHP 8.1+ enums
├── Events/                 # Domain events
├── Listeners/              # Event handlers
├── Jobs/                   # Queue jobs
├── Mail/                   # Mailable classes
└── Notifications/          # Notification classes

database/
├── factories/              # Model factories
├── migrations/             # Database migrations
└── seeders/                # Database seeders

routes/
├── api.php                 # API routes
├── web.php                 # Web routes
├── console.php             # Console routes
└── channels.php            # Broadcast channels

tests/
├── Feature/                # Feature/integration tests
├── Unit/                   # Unit tests
└── TestCase.php
```

## Service Layer Pattern

### Service Class Structure

```php
<?php

namespace App\Services;

use App\DTOs\CreateUserDTO;
use App\Models\User;
use App\Repositories\UserRepository;
use App\Events\UserCreated;
use App\Notifications\WelcomeNotification;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;

class UserService
{
    public function __construct(
        private UserRepository $userRepository,
        private NotificationService $notificationService
    ) {}

    public function create(CreateUserDTO $dto): User
    {
        return DB::transaction(function () use ($dto) {
            $user = $this->userRepository->create([
                'name' => $dto->name,
                'email' => $dto->email,
                'password' => Hash::make($dto->password),
            ]);

            // Side effects
            event(new UserCreated($user));
            $this->notificationService->sendWelcome($user);

            return $user;
        });
    }

    public function update(User $user, array $data): User
    {
        if (isset($data['password'])) {
            $data['password'] = Hash::make($data['password']);
        }

        return $this->userRepository->update($user, $data);
    }

    public function delete(User $user): void
    {
        DB::transaction(function () use ($user) {
            // Clean up related data
            $user->posts()->delete();
            $user->comments()->delete();

            $this->userRepository->delete($user);
        });
    }
}
```

### DTO Pattern

```php
<?php

namespace App\DTOs;

use Illuminate\Http\Request;

readonly class CreateUserDTO
{
    public function __construct(
        public string $name,
        public string $email,
        public string $password,
        public ?string $avatar = null,
    ) {}

    public static function fromRequest(Request $request): self
    {
        return new self(
            name: $request->validated('name'),
            email: $request->validated('email'),
            password: $request->validated('password'),
            avatar: $request->validated('avatar'),
        );
    }

    public static function fromArray(array $data): self
    {
        return new self(
            name: $data['name'],
            email: $data['email'],
            password: $data['password'],
            avatar: $data['avatar'] ?? null,
        );
    }
}
```

## Repository Pattern

### Repository Interface

```php
<?php

namespace App\Repositories\Contracts;

use Illuminate\Database\Eloquent\Collection;
use Illuminate\Pagination\LengthAwarePaginator;

interface RepositoryInterface
{
    public function all(): Collection;
    public function find(int $id): ?object;
    public function findOrFail(int $id): object;
    public function create(array $data): object;
    public function update(object $model, array $data): object;
    public function delete(object $model): void;
    public function paginate(int $perPage = 15): LengthAwarePaginator;
}
```

### Eloquent Repository Implementation

```php
<?php

namespace App\Repositories;

use App\Models\Post;
use App\Repositories\Contracts\PostRepositoryInterface;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Pagination\LengthAwarePaginator;

class PostRepository implements PostRepositoryInterface
{
    public function __construct(
        private Post $model
    ) {}

    public function find(int $id): ?Post
    {
        return $this->model->find($id);
    }

    public function findOrFail(int $id): Post
    {
        return $this->model->findOrFail($id);
    }

    public function create(array $data): Post
    {
        return $this->model->create($data);
    }

    public function update(Post $post, array $data): Post
    {
        $post->update($data);
        return $post->fresh();
    }

    public function delete(Post $post): void
    {
        $post->delete();
    }

    public function getPublished(int $perPage = 15): LengthAwarePaginator
    {
        return $this->model
            ->published()
            ->with(['user', 'category'])
            ->latest('published_at')
            ->paginate($perPage);
    }

    public function findBySlug(string $slug): ?Post
    {
        return $this->model
            ->where('slug', $slug)
            ->with(['user', 'category', 'tags'])
            ->first();
    }

    public function getByUser(int $userId, int $perPage = 15): LengthAwarePaginator
    {
        return $this->model
            ->where('user_id', $userId)
            ->latest()
            ->paginate($perPage);
    }
}
```

### Binding in Service Provider

```php
// app/Providers/RepositoryServiceProvider.php
public function register(): void
{
    $this->app->bind(
        PostRepositoryInterface::class,
        PostRepository::class
    );

    $this->app->bind(
        UserRepositoryInterface::class,
        UserRepository::class
    );
}
```

## Eloquent Best Practices

### Model Structure

```php
<?php

namespace App\Models;

use App\Enums\PostStatus;
use App\Models\Traits\HasSlug;
use App\Observers\PostObserver;
use Illuminate\Database\Eloquent\Attributes\ObservedBy;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\SoftDeletes;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Casts\Attribute;

#[ObservedBy(PostObserver::class)]
class Post extends Model
{
    use HasFactory, SoftDeletes, HasSlug;

    /**
     * Mass assignable attributes
     */
    protected $fillable = [
        'user_id',
        'category_id',
        'title',
        'slug',
        'content',
        'excerpt',
        'status',
        'published_at',
    ];

    /**
     * Attribute casting
     */
    protected $casts = [
        'status' => PostStatus::class,
        'published_at' => 'datetime',
        'metadata' => 'array',
    ];

    /**
     * Default attribute values
     */
    protected $attributes = [
        'status' => PostStatus::Draft,
    ];

    // ─────────────────────────────────────────────────────────────
    // RELATIONSHIPS
    // ─────────────────────────────────────────────────────────────

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }

    public function category(): BelongsTo
    {
        return $this->belongsTo(Category::class);
    }

    public function tags(): BelongsToMany
    {
        return $this->belongsToMany(Tag::class)
            ->withTimestamps();
    }

    public function comments(): HasMany
    {
        return $this->hasMany(Comment::class)
            ->latest();
    }

    // ─────────────────────────────────────────────────────────────
    // SCOPES
    // ─────────────────────────────────────────────────────────────

    public function scopePublished(Builder $query): Builder
    {
        return $query
            ->where('status', PostStatus::Published)
            ->whereNotNull('published_at')
            ->where('published_at', '<=', now());
    }

    public function scopeDraft(Builder $query): Builder
    {
        return $query->where('status', PostStatus::Draft);
    }

    public function scopeByCategory(Builder $query, int $categoryId): Builder
    {
        return $query->where('category_id', $categoryId);
    }

    public function scopeSearch(Builder $query, string $term): Builder
    {
        return $query->where(function ($q) use ($term) {
            $q->where('title', 'like', "%{$term}%")
              ->orWhere('content', 'like', "%{$term}%");
        });
    }

    // ─────────────────────────────────────────────────────────────
    // ACCESSORS & MUTATORS
    // ─────────────────────────────────────────────────────────────

    protected function excerpt(): Attribute
    {
        return Attribute::make(
            get: fn (?string $value) => $value ?? Str::limit($this->content, 150),
        );
    }

    protected function readTime(): Attribute
    {
        return Attribute::make(
            get: fn () => ceil(str_word_count($this->content) / 200),
        );
    }

    // ─────────────────────────────────────────────────────────────
    // BUSINESS LOGIC
    // ─────────────────────────────────────────────────────────────

    public function publish(): void
    {
        $this->update([
            'status' => PostStatus::Published,
            'published_at' => now(),
        ]);
    }

    public function archive(): void
    {
        $this->update([
            'status' => PostStatus::Archived,
        ]);
    }

    public function isPublished(): bool
    {
        return $this->status === PostStatus::Published
            && $this->published_at?->isPast();
    }
}
```

### Enum Definition

```php
<?php

namespace App\Enums;

enum PostStatus: string
{
    case Draft = 'draft';
    case Published = 'published';
    case Archived = 'archived';

    public function label(): string
    {
        return match ($this) {
            self::Draft => 'Draft',
            self::Published => 'Published',
            self::Archived => 'Archived',
        };
    }

    public function color(): string
    {
        return match ($this) {
            self::Draft => 'gray',
            self::Published => 'green',
            self::Archived => 'red',
        };
    }
}
```

### Eager Loading Patterns

```php
// GOOD: Eager load to prevent N+1
$posts = Post::with(['user', 'category', 'tags'])->get();

// GOOD: Nested eager loading
$posts = Post::with(['user.profile', 'comments.user'])->get();

// GOOD: Constrained eager loading
$posts = Post::with(['comments' => function ($query) {
    $query->latest()->limit(5);
}])->get();

// GOOD: Conditional eager loading in Resource
'user' => new UserResource($this->whenLoaded('user')),

// GOOD: Load count without full relation
$posts = Post::withCount('comments')->get();
// Access via $post->comments_count

// BAD: N+1 query problem
$posts = Post::all();
foreach ($posts as $post) {
    echo $post->user->name; // Queries for each post!
}
```

## Controller Patterns

### Thin Controller Example

```php
<?php

namespace App\Http\Controllers\Api\V1;

use App\Http\Controllers\Controller;
use App\Http\Requests\Post\StorePostRequest;
use App\Http\Requests\Post\UpdatePostRequest;
use App\Http\Resources\PostResource;
use App\Http\Resources\PostCollection;
use App\Models\Post;
use App\Services\PostService;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Response;

class PostController extends Controller
{
    public function __construct(
        private PostService $postService
    ) {}

    public function index(): PostCollection
    {
        return new PostCollection(
            $this->postService->paginate()
        );
    }

    public function store(StorePostRequest $request): JsonResponse
    {
        $post = $this->postService->create(
            $request->user(),
            $request->validated()
        );

        return (new PostResource($post))
            ->response()
            ->setStatusCode(Response::HTTP_CREATED);
    }

    public function show(Post $post): PostResource
    {
        return new PostResource(
            $post->load(['user', 'category', 'tags'])
        );
    }

    public function update(UpdatePostRequest $request, Post $post): PostResource
    {
        $post = $this->postService->update($post, $request->validated());

        return new PostResource($post);
    }

    public function destroy(Post $post): JsonResponse
    {
        $this->postService->delete($post);

        return response()->json(null, Response::HTTP_NO_CONTENT);
    }
}
```

## Form Request Validation

```php
<?php

namespace App\Http\Requests\Post;

use App\Enums\PostStatus;
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;
use Illuminate\Validation\Rules\Enum;

class StorePostRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'title' => [
                'required',
                'string',
                'max:255',
            ],
            'slug' => [
                'nullable',
                'string',
                'max:255',
                'unique:posts,slug',
            ],
            'content' => [
                'required',
                'string',
                'min:100',
            ],
            'category_id' => [
                'required',
                'exists:categories,id',
            ],
            'tags' => [
                'nullable',
                'array',
                'max:5',
            ],
            'tags.*' => [
                'exists:tags,id',
            ],
            'status' => [
                'sometimes',
                new Enum(PostStatus::class),
            ],
            'published_at' => [
                'nullable',
                'date',
                'after:now',
            ],
        ];
    }

    public function messages(): array
    {
        return [
            'title.required' => 'Le titre est obligatoire.',
            'content.min' => 'Le contenu doit contenir au moins 100 caractères.',
            'tags.max' => 'Vous ne pouvez pas ajouter plus de 5 tags.',
        ];
    }

    protected function prepareForValidation(): void
    {
        if ($this->slug) {
            $this->merge([
                'slug' => Str::slug($this->slug),
            ]);
        }
    }
}
```

## Query Builder Best Practices

```php
// Chunking for large datasets
Post::chunk(100, function ($posts) {
    foreach ($posts as $post) {
        // Process each post
    }
});

// Lazy loading for memory efficiency
Post::lazy()->each(function ($post) {
    // Process one at a time
});

// Conditional queries
Post::query()
    ->when($request->status, fn ($q, $status) => $q->where('status', $status))
    ->when($request->category_id, fn ($q, $id) => $q->where('category_id', $id))
    ->when($request->search, fn ($q, $term) => $q->search($term))
    ->paginate();

// Subqueries
$posts = Post::addSelect([
    'latest_comment' => Comment::select('body')
        ->whereColumn('post_id', 'posts.id')
        ->latest()
        ->limit(1),
])->get();
```

## Event-Driven Architecture

```php
// app/Events/PostPublished.php
class PostPublished
{
    use Dispatchable, InteractsWithSockets, SerializesModels;

    public function __construct(
        public Post $post
    ) {}
}

// app/Listeners/SendPostPublishedNotification.php
class SendPostPublishedNotification
{
    public function handle(PostPublished $event): void
    {
        $event->post->user->notify(
            new PostPublishedNotification($event->post)
        );
    }
}

// app/Listeners/IndexPostForSearch.php
class IndexPostForSearch implements ShouldQueue
{
    public function handle(PostPublished $event): void
    {
        SearchService::index($event->post);
    }
}

// app/Providers/EventServiceProvider.php
protected $listen = [
    PostPublished::class => [
        SendPostPublishedNotification::class,
        IndexPostForSearch::class,
    ],
];
```

## Best Practices Summary

### DO
- Use Form Requests for validation
- Use API Resources for response transformation
- Use Services for business logic
- Use Eager Loading to prevent N+1
- Use Enums for status fields
- Use Transactions for multi-step operations
- Use Events for side effects
- Use Policies for authorization

### DON'T
- Put business logic in controllers
- Use `Model::all()` without limits
- Forget to add indexes on foreign keys
- Use `$guarded = []` (mass assignment risk)
- Return Eloquent models directly in API
- Use raw SQL with user input
- Forget to handle exceptions
