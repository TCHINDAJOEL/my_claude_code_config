---
description: Enforce TDD workflow for Laravel. Write Feature/Unit tests first, then implement. Verify 80%+ coverage with php artisan test --coverage.
---

# Laravel TDD Command

This command enforces test-driven development methodology for Laravel applications.

## What This Command Does

1. **Identify test type**: Feature (API/HTTP) or Unit test
2. **Write failing tests first** (RED)
3. **Run tests**: Verify tests fail for the right reason
4. **Implement code**: Write minimal code to pass (GREEN)
5. **Refactor**: Improve while keeping tests green
6. **Check coverage**: Ensure 80%+ coverage

## When to Use

Use `/laravel-test` when:
- Implementing new API endpoints
- Adding new service methods
- Creating new models with business logic
- Fixing bugs (write failing test first)
- Building critical business logic

## TDD Cycle

```
RED     → Write failing test
GREEN   → Implement minimal code to pass
REFACTOR → Improve code, tests stay green
REPEAT  → Next test case
```

## Example Session: API Endpoint

```text
User: /laravel-test I need an endpoint to create a new post

Agent:
# TDD Session: Create Post Endpoint

## Step 1: Write Feature Test (RED)

```php
// tests/Feature/Api/V1/PostControllerTest.php
<?php

namespace Tests\Feature\Api\V1;

use App\Models\Category;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Sanctum\Sanctum;
use Tests\TestCase;

class PostControllerTest extends TestCase
{
    use RefreshDatabase;

    public function test_authenticated_user_can_create_post(): void
    {
        // Arrange
        $user = User::factory()->create();
        $category = Category::factory()->create();
        Sanctum::actingAs($user);

        // Act
        $response = $this->postJson('/api/v1/posts', [
            'title' => 'My New Post',
            'content' => str_repeat('This is content. ', 20),
            'category_id' => $category->id,
        ]);

        // Assert
        $response->assertCreated()
            ->assertJsonPath('data.attributes.title', 'My New Post');

        $this->assertDatabaseHas('posts', [
            'title' => 'My New Post',
            'user_id' => $user->id,
        ]);
    }

    public function test_unauthenticated_user_cannot_create_post(): void
    {
        $response = $this->postJson('/api/v1/posts', [
            'title' => 'Test',
        ]);

        $response->assertUnauthorized();
    }

    public function test_validation_errors_are_returned(): void
    {
        Sanctum::actingAs(User::factory()->create());

        $response = $this->postJson('/api/v1/posts', []);

        $response->assertUnprocessable()
            ->assertJsonValidationErrors(['title', 'content', 'category_id']);
    }
}
```

## Step 2: Run Tests - Verify FAIL

```bash
php artisan test --filter PostControllerTest

FAIL  Tests\Feature\Api\V1\PostControllerTest
✕ authenticated user can create post
✕ unauthenticated user cannot create post
✕ validation errors are returned
```

✓ Tests fail as expected (route not found).

## Step 3: Implement Code (GREEN)

### 3a. Create Route

```php
// routes/api.php
Route::middleware('auth:sanctum')->group(function () {
    Route::post('posts', [PostController::class, 'store']);
});
```

### 3b. Create Form Request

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
        ];
    }
}
```

### 3c. Create Controller

```php
// app/Http/Controllers/Api/V1/PostController.php
<?php

namespace App\Http\Controllers\Api\V1;

use App\Http\Controllers\Controller;
use App\Http\Requests\Post\StorePostRequest;
use App\Http\Resources\PostResource;
use App\Services\PostService;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Response;

class PostController extends Controller
{
    public function __construct(
        private PostService $postService
    ) {}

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
}
```

### 3d. Create Service

```php
// app/Services/PostService.php
<?php

namespace App\Services;

use App\Models\Post;
use App\Models\User;
use Illuminate\Support\Str;

class PostService
{
    public function create(User $user, array $data): Post
    {
        return Post::create([
            'user_id' => $user->id,
            'title' => $data['title'],
            'slug' => Str::slug($data['title']),
            'content' => $data['content'],
            'category_id' => $data['category_id'],
        ]);
    }
}
```

## Step 4: Run Tests - Verify PASS

```bash
php artisan test --filter PostControllerTest

PASS  Tests\Feature\Api\V1\PostControllerTest
✓ authenticated user can create post
✓ unauthenticated user cannot create post
✓ validation errors are returned

Tests:    3 passed
```

## Step 5: Check Coverage

```bash
php artisan test --coverage --filter PostControllerTest

Coverage: 92%
```

## TDD Complete!
```

## Test Types

### Feature Tests (API/HTTP)
```php
// Test full HTTP request/response cycle
$response = $this->postJson('/api/v1/posts', $data);
$response->assertCreated();
```

### Unit Tests (Isolated)
```php
// Test single class/method in isolation
$service = new PostService($mockRepo);
$result = $service->create($user, $data);
$this->assertEquals('expected', $result->title);
```

## Common Assertions

### HTTP Response
```php
$response->assertOk();           // 200
$response->assertCreated();      // 201
$response->assertNoContent();    // 204
$response->assertUnauthorized(); // 401
$response->assertForbidden();    // 403
$response->assertNotFound();     // 404
$response->assertUnprocessable(); // 422
```

### JSON
```php
$response->assertJson(['key' => 'value']);
$response->assertJsonPath('data.id', 1);
$response->assertJsonCount(5, 'data');
$response->assertJsonStructure(['data' => ['id', 'type']]);
$response->assertJsonValidationErrors(['email']);
```

### Database
```php
$this->assertDatabaseHas('posts', ['title' => 'Test']);
$this->assertDatabaseMissing('posts', ['title' => 'Deleted']);
$this->assertSoftDeleted('posts', ['id' => 1]);
$this->assertDatabaseCount('posts', 5);
```

## Coverage Commands

```bash
# Basic test
php artisan test

# With coverage
php artisan test --coverage

# Minimum coverage threshold
php artisan test --coverage --min=80

# Specific file
php artisan test tests/Feature/Api/V1/PostControllerTest.php

# Specific method
php artisan test --filter test_can_create_post

# Parallel execution
php artisan test --parallel

# Stop on failure
php artisan test --stop-on-failure
```

## Coverage Targets

| Code Type | Target |
|-----------|--------|
| Critical business logic | 100% |
| API endpoints | 90%+ |
| Services | 85%+ |
| Models | 80%+ |
| Overall | 80%+ |

## TDD Best Practices

**DO:**
- Write test FIRST, before any implementation
- Run tests after each change
- Test behavior, not implementation
- Use factories for test data
- Keep tests independent

**DON'T:**
- Write implementation before tests
- Skip the RED phase
- Test private methods directly
- Use real external services
- Share state between tests

## Related Commands

- `/laravel-review` - Review code after implementation
- `/laravel-migrate` - Run migrations
- `/verify` - Full verification loop

## Related Skills

- `skills/laravel-testing/`
- `skills/laravel-patterns/`
