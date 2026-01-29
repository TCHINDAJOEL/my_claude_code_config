---
description: Generate RESTful API endpoints with Laravel. Creates controller, routes, form requests, resources, and tests following best practices.
---

# Laravel API Command

This command generates complete RESTful API endpoints following Laravel best practices.

## What This Command Does

1. **Design endpoints**: Define RESTful routes
2. **Create controller**: Thin controller with dependency injection
3. **Create form requests**: Validation classes
4. **Create resources**: API response transformers
5. **Add routes**: Register in api.php
6. **Generate tests**: Feature tests for all endpoints

## When to Use

Use `/laravel-api` when:
- Creating new API resources
- Adding CRUD endpoints
- Designing new API features
- Standardizing existing endpoints

## API Generation Process

```
DESIGN   → Plan endpoints and responses
SCAFFOLD → Generate files
IMPLEMENT → Add business logic
TEST     → Write feature tests
DOCUMENT → Update API docs
```

## Example Session: Posts API

```text
User: /laravel-api I need a complete posts API with CRUD and publish action

Agent:
# API Generation: Posts Resource

## Step 1: Design Endpoints

| Method | Endpoint | Action | Auth |
|--------|----------|--------|------|
| GET | /api/v1/posts | List posts | No |
| GET | /api/v1/posts/{post} | Get post | No |
| POST | /api/v1/posts | Create post | Yes |
| PUT | /api/v1/posts/{post} | Update post | Yes |
| DELETE | /api/v1/posts/{post} | Delete post | Yes |
| POST | /api/v1/posts/{post}/publish | Publish post | Yes |

## Step 2: Create Form Requests

### StorePostRequest
```php
// app/Http/Requests/Post/StorePostRequest.php
<?php

namespace App\Http\Requests\Post;

use Illuminate\Foundation\Http\FormRequest;

class StorePostRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'title' => ['required', 'string', 'max:255'],
            'content' => ['required', 'string', 'min:100'],
            'category_id' => ['required', 'exists:categories,id'],
            'tags' => ['nullable', 'array', 'max:5'],
            'tags.*' => ['exists:tags,id'],
        ];
    }
}
```

### UpdatePostRequest
```php
// app/Http/Requests/Post/UpdatePostRequest.php
<?php

namespace App\Http\Requests\Post;

use Illuminate\Foundation\Http\FormRequest;

class UpdatePostRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('update', $this->route('post'));
    }

    public function rules(): array
    {
        return [
            'title' => ['sometimes', 'string', 'max:255'],
            'content' => ['sometimes', 'string', 'min:100'],
            'category_id' => ['sometimes', 'exists:categories,id'],
            'tags' => ['nullable', 'array', 'max:5'],
            'tags.*' => ['exists:tags,id'],
        ];
    }
}
```

## Step 3: Create API Resource

```php
// app/Http/Resources/PostResource.php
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
                    $request->routeIs('api.v1.posts.show'),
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
            ],

            'meta' => [
                'comments_count' => $this->whenCounted('comments'),
            ],

            'permissions' => [
                'can_update' => $request->user()?->can('update', $this->resource),
                'can_delete' => $request->user()?->can('delete', $this->resource),
            ],

            'links' => [
                'self' => route('api.v1.posts.show', $this->slug),
            ],
        ];
    }
}
```

### Collection Resource
```php
// app/Http/Resources/PostCollection.php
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
            ],
        ];
    }
}
```

## Step 4: Create Controller

```php
// app/Http/Controllers/Api/V1/PostController.php
<?php

namespace App\Http\Controllers\Api\V1;

use App\Http\Controllers\Controller;
use App\Http\Requests\Post\StorePostRequest;
use App\Http\Requests\Post\UpdatePostRequest;
use App\Http\Resources\PostCollection;
use App\Http\Resources\PostResource;
use App\Models\Post;
use App\Services\PostService;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Http\Response;

class PostController extends Controller
{
    public function __construct(
        private PostService $postService
    ) {}

    /**
     * GET /api/v1/posts
     */
    public function index(Request $request): PostCollection
    {
        $posts = $this->postService->list(
            filters: $request->only(['status', 'category_id']),
            sort: $request->get('sort', '-published_at'),
            perPage: $request->integer('per_page', 15)
        );

        return new PostCollection($posts);
    }

    /**
     * POST /api/v1/posts
     */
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

    /**
     * GET /api/v1/posts/{post:slug}
     */
    public function show(Post $post): PostResource
    {
        return new PostResource(
            $post->load(['user', 'category', 'tags'])
        );
    }

    /**
     * PUT /api/v1/posts/{post}
     */
    public function update(UpdatePostRequest $request, Post $post): PostResource
    {
        $post = $this->postService->update($post, $request->validated());

        return new PostResource($post);
    }

    /**
     * DELETE /api/v1/posts/{post}
     */
    public function destroy(Post $post): JsonResponse
    {
        $this->authorize('delete', $post);

        $this->postService->delete($post);

        return response()->json(null, Response::HTTP_NO_CONTENT);
    }

    /**
     * POST /api/v1/posts/{post}/publish
     */
    public function publish(Post $post): PostResource
    {
        $this->authorize('publish', $post);

        $post = $this->postService->publish($post);

        return new PostResource($post);
    }
}
```

## Step 5: Register Routes

```php
// routes/api.php
use App\Http\Controllers\Api\V1\PostController;

Route::prefix('v1')->name('api.v1.')->group(function () {
    // Public routes
    Route::get('posts', [PostController::class, 'index'])->name('posts.index');
    Route::get('posts/{post:slug}', [PostController::class, 'show'])->name('posts.show');

    // Protected routes
    Route::middleware('auth:sanctum')->group(function () {
        Route::post('posts', [PostController::class, 'store'])->name('posts.store');
        Route::put('posts/{post}', [PostController::class, 'update'])->name('posts.update');
        Route::delete('posts/{post}', [PostController::class, 'destroy'])->name('posts.destroy');
        Route::post('posts/{post}/publish', [PostController::class, 'publish'])->name('posts.publish');
    });
});
```

## Step 6: Create Policy

```php
// app/Policies/PostPolicy.php
<?php

namespace App\Policies;

use App\Models\Post;
use App\Models\User;

class PostPolicy
{
    public function update(User $user, Post $post): bool
    {
        return $user->id === $post->user_id || $user->isAdmin();
    }

    public function delete(User $user, Post $post): bool
    {
        return $user->id === $post->user_id || $user->isAdmin();
    }

    public function publish(User $user, Post $post): bool
    {
        return $user->id === $post->user_id;
    }
}
```

## Step 7: Generate Tests

```php
// tests/Feature/Api/V1/PostControllerTest.php
<?php

namespace Tests\Feature\Api\V1;

use App\Models\Category;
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

        $response = $this->getJson('/api/v1/posts');

        $response->assertOk()
            ->assertJsonCount(5, 'data');
    }

    public function test_can_get_single_post(): void
    {
        $post = Post::factory()->published()->create();

        $response = $this->getJson("/api/v1/posts/{$post->slug}");

        $response->assertOk()
            ->assertJsonPath('data.id', $post->id);
    }

    public function test_authenticated_user_can_create_post(): void
    {
        $user = User::factory()->create();
        $category = Category::factory()->create();
        Sanctum::actingAs($user);

        $response = $this->postJson('/api/v1/posts', [
            'title' => 'Test Post',
            'content' => str_repeat('Content ', 50),
            'category_id' => $category->id,
        ]);

        $response->assertCreated();
    }

    public function test_user_can_update_own_post(): void
    {
        $user = User::factory()->create();
        $post = Post::factory()->create(['user_id' => $user->id]);
        Sanctum::actingAs($user);

        $response = $this->putJson("/api/v1/posts/{$post->id}", [
            'title' => 'Updated',
        ]);

        $response->assertOk();
    }

    public function test_user_cannot_update_others_post(): void
    {
        $post = Post::factory()->create();
        Sanctum::actingAs(User::factory()->create());

        $response = $this->putJson("/api/v1/posts/{$post->id}", [
            'title' => 'Hacked',
        ]);

        $response->assertForbidden();
    }

    public function test_user_can_delete_own_post(): void
    {
        $user = User::factory()->create();
        $post = Post::factory()->create(['user_id' => $user->id]);
        Sanctum::actingAs($user);

        $response = $this->deleteJson("/api/v1/posts/{$post->id}");

        $response->assertNoContent();
    }

    public function test_user_can_publish_draft(): void
    {
        $user = User::factory()->create();
        $post = Post::factory()->draft()->create(['user_id' => $user->id]);
        Sanctum::actingAs($user);

        $response = $this->postJson("/api/v1/posts/{$post->id}/publish");

        $response->assertOk()
            ->assertJsonPath('data.attributes.status', 'published');
    }
}
```

## API Complete!
```

## Response Format

### Success
```json
{
    "data": {
        "id": 1,
        "type": "posts",
        "attributes": {...}
    }
}
```

### Collection with Pagination
```json
{
    "data": [...],
    "links": {"first": "...", "last": "...", "prev": null, "next": "..."},
    "meta": {"current_page": 1, "per_page": 15, "total": 50}
}
```

### Error
```json
{
    "message": "The given data was invalid.",
    "errors": {"title": ["The title field is required."]}
}
```

## Related Commands

- `/laravel-test` - Write additional tests
- `/laravel-review` - Review generated code
- `/laravel-migrate` - Create database tables

## Related Skills

- `skills/laravel-api/`
- `skills/laravel-patterns/`
