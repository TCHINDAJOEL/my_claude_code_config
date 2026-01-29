---
name: laravel-api
description: Laravel RESTful API design patterns, versioning, authentication, rate limiting, and response formatting best practices.
---

# Laravel API Development

Best practices for building RESTful APIs with Laravel.

## API Project Structure

```
app/
├── Http/
│   ├── Controllers/
│   │   └── Api/
│   │       ├── V1/                 # API Version 1
│   │       │   ├── AuthController.php
│   │       │   ├── UserController.php
│   │       │   └── PostController.php
│   │       └── V2/                 # API Version 2
│   ├── Middleware/
│   │   ├── ForceJsonResponse.php
│   │   └── ApiVersion.php
│   ├── Requests/
│   │   ├── Auth/
│   │   │   ├── LoginRequest.php
│   │   │   └── RegisterRequest.php
│   │   └── Post/
│   │       ├── StorePostRequest.php
│   │       └── UpdatePostRequest.php
│   └── Resources/
│       ├── UserResource.php
│       ├── UserCollection.php
│       ├── PostResource.php
│       └── PostCollection.php
routes/
└── api.php
```

## Route Organization

```php
<?php
// routes/api.php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\Api\V1;

/*
|--------------------------------------------------------------------------
| API V1 Routes
|--------------------------------------------------------------------------
*/
Route::prefix('v1')->name('api.v1.')->group(function () {

    // Public routes
    Route::prefix('auth')->name('auth.')->group(function () {
        Route::post('register', [V1\AuthController::class, 'register'])->name('register');
        Route::post('login', [V1\AuthController::class, 'login'])->name('login');
        Route::post('forgot-password', [V1\AuthController::class, 'forgotPassword'])->name('forgot-password');
        Route::post('reset-password', [V1\AuthController::class, 'resetPassword'])->name('reset-password');
    });

    // Public resource routes
    Route::get('posts', [V1\PostController::class, 'index'])->name('posts.index');
    Route::get('posts/{post:slug}', [V1\PostController::class, 'show'])->name('posts.show');
    Route::get('categories', [V1\CategoryController::class, 'index'])->name('categories.index');

    // Protected routes
    Route::middleware('auth:sanctum')->group(function () {

        // Auth
        Route::prefix('auth')->name('auth.')->group(function () {
            Route::post('logout', [V1\AuthController::class, 'logout'])->name('logout');
            Route::get('user', [V1\AuthController::class, 'user'])->name('user');
            Route::post('refresh', [V1\AuthController::class, 'refresh'])->name('refresh');
        });

        // Users
        Route::apiResource('users', V1\UserController::class);
        Route::get('users/{user}/posts', [V1\UserController::class, 'posts'])->name('users.posts');

        // Posts (authenticated actions)
        Route::post('posts', [V1\PostController::class, 'store'])->name('posts.store');
        Route::put('posts/{post}', [V1\PostController::class, 'update'])->name('posts.update');
        Route::delete('posts/{post}', [V1\PostController::class, 'destroy'])->name('posts.destroy');
        Route::post('posts/{post}/publish', [V1\PostController::class, 'publish'])->name('posts.publish');

        // Comments (nested resource)
        Route::apiResource('posts.comments', V1\CommentController::class)->shallow();
    });
});
```

## Authentication with Sanctum

### Auth Controller

```php
<?php

namespace App\Http\Controllers\Api\V1;

use App\Http\Controllers\Controller;
use App\Http\Requests\Auth\LoginRequest;
use App\Http\Requests\Auth\RegisterRequest;
use App\Http\Resources\UserResource;
use App\Models\User;
use App\Services\AuthService;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\ValidationException;

class AuthController extends Controller
{
    public function __construct(
        private AuthService $authService
    ) {}

    public function register(RegisterRequest $request): JsonResponse
    {
        $user = $this->authService->register($request->validated());
        $token = $user->createToken('auth-token')->plainTextToken;

        return response()->json([
            'message' => 'User registered successfully',
            'data' => [
                'user' => new UserResource($user),
                'token' => $token,
                'token_type' => 'Bearer',
            ],
        ], Response::HTTP_CREATED);
    }

    public function login(LoginRequest $request): JsonResponse
    {
        $user = User::where('email', $request->email)->first();

        if (!$user || !Hash::check($request->password, $user->password)) {
            throw ValidationException::withMessages([
                'email' => ['The provided credentials are incorrect.'],
            ]);
        }

        // Revoke existing tokens (optional - for single device login)
        // $user->tokens()->delete();

        $token = $user->createToken('auth-token')->plainTextToken;

        return response()->json([
            'message' => 'Login successful',
            'data' => [
                'user' => new UserResource($user),
                'token' => $token,
                'token_type' => 'Bearer',
            ],
        ]);
    }

    public function logout(Request $request): JsonResponse
    {
        $request->user()->currentAccessToken()->delete();

        return response()->json([
            'message' => 'Logged out successfully',
        ]);
    }

    public function user(Request $request): UserResource
    {
        return new UserResource(
            $request->user()->load(['profile', 'roles'])
        );
    }
}
```

### Login Request

```php
<?php

namespace App\Http\Requests\Auth;

use Illuminate\Foundation\Http\FormRequest;

class LoginRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'email' => ['required', 'email'],
            'password' => ['required', 'string'],
            'device_name' => ['sometimes', 'string', 'max:255'],
        ];
    }
}
```

## API Resources

### Single Resource

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class PostResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'type' => 'posts',

            'attributes' => [
                'title' => $this->title,
                'slug' => $this->slug,
                'excerpt' => $this->excerpt,
                'content' => $this->when(
                    $this->shouldShowContent($request),
                    $this->content
                ),
                'status' => $this->status->value,
                'read_time' => $this->read_time,
                'published_at' => $this->published_at?->toISOString(),
                'created_at' => $this->created_at->toISOString(),
                'updated_at' => $this->updated_at->toISOString(),
            ],

            'relationships' => [
                'author' => new UserResource($this->whenLoaded('user')),
                'category' => new CategoryResource($this->whenLoaded('category')),
                'tags' => TagResource::collection($this->whenLoaded('tags')),
                'comments' => CommentResource::collection($this->whenLoaded('comments')),
            ],

            'meta' => [
                'comments_count' => $this->whenCounted('comments'),
                'likes_count' => $this->whenCounted('likes'),
                'is_liked' => $this->when(
                    $request->user(),
                    fn () => $this->isLikedBy($request->user())
                ),
            ],

            'permissions' => [
                'can_update' => $request->user()?->can('update', $this->resource),
                'can_delete' => $request->user()?->can('delete', $this->resource),
                'can_publish' => $request->user()?->can('publish', $this->resource),
            ],

            'links' => [
                'self' => route('api.v1.posts.show', $this->slug),
                'author' => route('api.v1.users.show', $this->user_id),
            ],
        ];
    }

    private function shouldShowContent(Request $request): bool
    {
        // Show full content on single resource, excerpt on list
        return $request->route()->getName() === 'api.v1.posts.show';
    }
}
```

### Collection Resource

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\ResourceCollection;

class PostCollection extends ResourceCollection
{
    public $collects = PostResource::class;

    public function toArray(Request $request): array
    {
        return [
            'data' => $this->collection,
        ];
    }

    public function with(Request $request): array
    {
        return [
            'meta' => [
                'api_version' => 'v1',
                'documentation' => config('app.api_docs_url'),
            ],
            'links' => [
                'self' => $request->fullUrl(),
            ],
        ];
    }

    public function paginationInformation($request, $paginated, $default): array
    {
        return [
            'meta' => array_merge($default['meta'], [
                'api_version' => 'v1',
            ]),
        ];
    }
}
```

## Response Format Standardization

### Response Trait

```php
<?php

namespace App\Traits;

use Illuminate\Http\JsonResponse;
use Illuminate\Http\Response;

trait ApiResponse
{
    protected function success(
        mixed $data = null,
        string $message = 'Success',
        int $code = Response::HTTP_OK
    ): JsonResponse {
        return response()->json([
            'success' => true,
            'message' => $message,
            'data' => $data,
        ], $code);
    }

    protected function created(
        mixed $data = null,
        string $message = 'Resource created successfully'
    ): JsonResponse {
        return $this->success($data, $message, Response::HTTP_CREATED);
    }

    protected function noContent(): JsonResponse
    {
        return response()->json(null, Response::HTTP_NO_CONTENT);
    }

    protected function error(
        string $message = 'Error',
        int $code = Response::HTTP_BAD_REQUEST,
        array $errors = []
    ): JsonResponse {
        $response = [
            'success' => false,
            'message' => $message,
        ];

        if (!empty($errors)) {
            $response['errors'] = $errors;
        }

        return response()->json($response, $code);
    }

    protected function notFound(string $message = 'Resource not found'): JsonResponse
    {
        return $this->error($message, Response::HTTP_NOT_FOUND);
    }

    protected function unauthorized(string $message = 'Unauthorized'): JsonResponse
    {
        return $this->error($message, Response::HTTP_UNAUTHORIZED);
    }

    protected function forbidden(string $message = 'Forbidden'): JsonResponse
    {
        return $this->error($message, Response::HTTP_FORBIDDEN);
    }

    protected function validationError(array $errors): JsonResponse
    {
        return $this->error(
            'The given data was invalid.',
            Response::HTTP_UNPROCESSABLE_ENTITY,
            $errors
        );
    }
}
```

## Exception Handling

### Custom API Exception Handler

```php
<?php

namespace App\Exceptions;

use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Auth\AuthenticationException;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Illuminate\Foundation\Exceptions\Handler as ExceptionHandler;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Validation\ValidationException;
use Symfony\Component\HttpKernel\Exception\HttpException;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;
use Throwable;

class Handler extends ExceptionHandler
{
    public function render($request, Throwable $e)
    {
        if ($request->expectsJson() || $request->is('api/*')) {
            return $this->handleApiException($request, $e);
        }

        return parent::render($request, $e);
    }

    private function handleApiException(Request $request, Throwable $e): JsonResponse
    {
        return match (true) {
            $e instanceof ValidationException => $this->validationResponse($e),
            $e instanceof AuthenticationException => $this->errorResponse('Unauthenticated.', 401),
            $e instanceof AuthorizationException => $this->errorResponse('Forbidden.', 403),
            $e instanceof ModelNotFoundException => $this->errorResponse('Resource not found.', 404),
            $e instanceof NotFoundHttpException => $this->errorResponse('Endpoint not found.', 404),
            $e instanceof HttpException => $this->errorResponse($e->getMessage(), $e->getStatusCode()),
            default => $this->handleUnexpectedError($e),
        };
    }

    private function validationResponse(ValidationException $e): JsonResponse
    {
        return response()->json([
            'success' => false,
            'message' => 'The given data was invalid.',
            'errors' => $e->errors(),
        ], 422);
    }

    private function errorResponse(string $message, int $status): JsonResponse
    {
        return response()->json([
            'success' => false,
            'message' => $message,
        ], $status);
    }

    private function handleUnexpectedError(Throwable $e): JsonResponse
    {
        // Log the error
        report($e);

        $message = config('app.debug')
            ? $e->getMessage()
            : 'An unexpected error occurred.';

        return response()->json([
            'success' => false,
            'message' => $message,
            'exception' => config('app.debug') ? [
                'type' => get_class($e),
                'file' => $e->getFile(),
                'line' => $e->getLine(),
            ] : null,
        ], 500);
    }
}
```

## Rate Limiting

### Configuration

```php
<?php
// app/Providers/RouteServiceProvider.php

use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Facades\RateLimiter;

protected function configureRateLimiting(): void
{
    // Default API limit
    RateLimiter::for('api', function (Request $request) {
        return Limit::perMinute(60)->by(
            $request->user()?->id ?: $request->ip()
        );
    });

    // Strict limit for auth endpoints
    RateLimiter::for('auth', function (Request $request) {
        return Limit::perMinute(5)->by($request->ip())
            ->response(function () {
                return response()->json([
                    'success' => false,
                    'message' => 'Too many login attempts. Please try again later.',
                ], 429);
            });
    });

    // Higher limit for authenticated users
    RateLimiter::for('authenticated', function (Request $request) {
        return $request->user()
            ? Limit::perMinute(120)->by($request->user()->id)
            : Limit::perMinute(30)->by($request->ip());
    });

    // Tiered limits based on subscription
    RateLimiter::for('tiered', function (Request $request) {
        $user = $request->user();

        if (!$user) {
            return Limit::perMinute(10)->by($request->ip());
        }

        return match ($user->subscription_tier) {
            'premium' => Limit::perMinute(300)->by($user->id),
            'pro' => Limit::perMinute(120)->by($user->id),
            default => Limit::perMinute(60)->by($user->id),
        };
    });
}
```

### Apply Rate Limiting

```php
// routes/api.php

// Auth routes with strict limiting
Route::middleware('throttle:auth')->group(function () {
    Route::post('login', [AuthController::class, 'login']);
    Route::post('register', [AuthController::class, 'register']);
});

// Protected routes with tiered limiting
Route::middleware(['auth:sanctum', 'throttle:tiered'])->group(function () {
    Route::apiResource('posts', PostController::class);
});
```

## Query Parameters & Filtering

### Filter Request

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class IndexPostRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'filter.status' => ['sometimes', 'string', 'in:draft,published,archived'],
            'filter.category_id' => ['sometimes', 'integer', 'exists:categories,id'],
            'filter.user_id' => ['sometimes', 'integer', 'exists:users,id'],
            'filter.search' => ['sometimes', 'string', 'max:255'],
            'sort' => ['sometimes', 'string', 'in:created_at,-created_at,title,-title,published_at,-published_at'],
            'include' => ['sometimes', 'string'],
            'per_page' => ['sometimes', 'integer', 'min:1', 'max:100'],
            'page' => ['sometimes', 'integer', 'min:1'],
        ];
    }
}
```

### Query Builder Service

```php
<?php

namespace App\Services;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Http\Request;

class QueryBuilderService
{
    public function apply(Builder $query, Request $request): Builder
    {
        return $query
            ->when($request->input('filter'), fn ($q) => $this->applyFilters($q, $request))
            ->when($request->input('sort'), fn ($q) => $this->applySort($q, $request))
            ->when($request->input('include'), fn ($q) => $this->applyIncludes($q, $request));
    }

    private function applyFilters(Builder $query, Request $request): Builder
    {
        $filters = $request->input('filter', []);

        foreach ($filters as $field => $value) {
            if (method_exists($this, $method = 'filter' . ucfirst($field))) {
                $this->$method($query, $value);
            } else {
                $query->where($field, $value);
            }
        }

        return $query;
    }

    private function filterSearch(Builder $query, string $value): void
    {
        $query->where(function ($q) use ($value) {
            $q->where('title', 'like', "%{$value}%")
              ->orWhere('content', 'like', "%{$value}%");
        });
    }

    private function applySort(Builder $query, Request $request): Builder
    {
        $sort = $request->input('sort', '-created_at');
        $direction = str_starts_with($sort, '-') ? 'desc' : 'asc';
        $field = ltrim($sort, '-');

        return $query->orderBy($field, $direction);
    }

    private function applyIncludes(Builder $query, Request $request): Builder
    {
        $includes = explode(',', $request->input('include', ''));
        $allowed = ['user', 'category', 'tags', 'comments'];

        $validIncludes = array_intersect($includes, $allowed);

        return $query->with($validIncludes);
    }
}
```

## API Versioning

### Header-Based Versioning Middleware

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;

class ApiVersion
{
    public function handle(Request $request, Closure $next)
    {
        $version = $request->header('Accept-Version', 'v1');

        config(['api.version' => $version]);

        return $next($request);
    }
}
```

### URL-Based Versioning (Recommended)

```php
// routes/api.php
Route::prefix('v1')->name('api.v1.')->group(base_path('routes/api/v1.php'));
Route::prefix('v2')->name('api.v2.')->group(base_path('routes/api/v2.php'));

// routes/api/v1.php
Route::apiResource('posts', V1\PostController::class);

// routes/api/v2.php
Route::apiResource('posts', V2\PostController::class);
```

## API Testing

```php
<?php

namespace Tests\Feature\Api\V1;

use App\Models\Post;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Sanctum\Sanctum;
use Tests\TestCase;

class PostControllerTest extends TestCase
{
    use RefreshDatabase;

    public function test_can_list_published_posts(): void
    {
        Post::factory()->count(5)->published()->create();
        Post::factory()->count(3)->draft()->create();

        $response = $this->getJson('/api/v1/posts');

        $response->assertOk()
            ->assertJsonCount(5, 'data')
            ->assertJsonStructure([
                'data' => [
                    '*' => [
                        'id',
                        'type',
                        'attributes' => ['title', 'slug', 'excerpt'],
                    ],
                ],
                'meta',
                'links',
            ]);
    }

    public function test_authenticated_user_can_create_post(): void
    {
        $user = User::factory()->create();
        Sanctum::actingAs($user);

        $response = $this->postJson('/api/v1/posts', [
            'title' => 'Test Post',
            'content' => str_repeat('Content ', 50),
            'category_id' => Category::factory()->create()->id,
        ]);

        $response->assertCreated()
            ->assertJsonPath('data.attributes.title', 'Test Post');

        $this->assertDatabaseHas('posts', [
            'title' => 'Test Post',
            'user_id' => $user->id,
        ]);
    }

    public function test_unauthenticated_user_cannot_create_post(): void
    {
        $response = $this->postJson('/api/v1/posts', [
            'title' => 'Test Post',
            'content' => 'Content',
        ]);

        $response->assertUnauthorized();
    }

    public function test_validation_errors_are_returned_correctly(): void
    {
        Sanctum::actingAs(User::factory()->create());

        $response = $this->postJson('/api/v1/posts', []);

        $response->assertUnprocessable()
            ->assertJsonValidationErrors(['title', 'content', 'category_id']);
    }
}
```

## CORS Configuration

```php
<?php
// config/cors.php

return [
    'paths' => ['api/*', 'sanctum/csrf-cookie'],
    'allowed_methods' => ['*'],
    'allowed_origins' => explode(',', env('CORS_ALLOWED_ORIGINS', '*')),
    'allowed_origins_patterns' => [],
    'allowed_headers' => ['*'],
    'exposed_headers' => ['X-RateLimit-Limit', 'X-RateLimit-Remaining'],
    'max_age' => 0,
    'supports_credentials' => true,
];
```
