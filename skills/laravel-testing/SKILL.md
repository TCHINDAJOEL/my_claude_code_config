---
name: laravel-testing
description: Laravel testing best practices with PHPUnit, Feature tests, Unit tests, database testing, and test-driven development workflow.
---

# Laravel Testing

Comprehensive testing patterns and best practices for Laravel applications.

## Testing Structure

```
tests/
├── Feature/
│   ├── Api/
│   │   └── V1/
│   │       ├── AuthControllerTest.php
│   │       ├── PostControllerTest.php
│   │       └── UserControllerTest.php
│   ├── Console/
│   │   └── CommandTest.php
│   └── Services/
│       └── PostServiceTest.php
├── Unit/
│   ├── Models/
│   │   ├── PostTest.php
│   │   └── UserTest.php
│   ├── Services/
│   │   └── SlugGeneratorTest.php
│   └── Rules/
│       └── CustomRuleTest.php
├── Pest.php              # Pest configuration (if using Pest)
├── TestCase.php          # Base test case
└── CreatesApplication.php
```

## Base Test Case Setup

```php
<?php

namespace Tests;

use Illuminate\Foundation\Testing\TestCase as BaseTestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Notification;

abstract class TestCase extends BaseTestCase
{
    use CreatesApplication, RefreshDatabase;

    protected function setUp(): void
    {
        parent::setUp();

        // Fake events and notifications by default
        Event::fake();
        Notification::fake();
    }

    /**
     * Helper to create authenticated user
     */
    protected function actingAsUser(array $attributes = []): \App\Models\User
    {
        $user = \App\Models\User::factory()->create($attributes);
        $this->actingAs($user);
        return $user;
    }

    /**
     * Helper to create admin user
     */
    protected function actingAsAdmin(): \App\Models\User
    {
        return $this->actingAsUser(['is_admin' => true]);
    }
}
```

## Feature Tests (API)

### API Controller Test

```php
<?php

namespace Tests\Feature\Api\V1;

use App\Models\Category;
use App\Models\Post;
use App\Models\User;
use App\Enums\PostStatus;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Sanctum\Sanctum;
use Tests\TestCase;

class PostControllerTest extends TestCase
{
    use RefreshDatabase;

    // ─────────────────────────────────────────────────────────────
    // INDEX TESTS
    // ─────────────────────────────────────────────────────────────

    public function test_can_list_published_posts(): void
    {
        // Arrange
        Post::factory()->count(5)->published()->create();
        Post::factory()->count(3)->draft()->create();

        // Act
        $response = $this->getJson('/api/v1/posts');

        // Assert
        $response->assertOk()
            ->assertJsonCount(5, 'data')
            ->assertJsonStructure([
                'data' => [
                    '*' => [
                        'id',
                        'type',
                        'attributes' => [
                            'title',
                            'slug',
                            'excerpt',
                            'status',
                            'published_at',
                        ],
                    ],
                ],
                'links',
                'meta' => ['current_page', 'per_page', 'total'],
            ]);
    }

    public function test_can_filter_posts_by_category(): void
    {
        $category = Category::factory()->create();
        Post::factory()->count(3)->published()->create(['category_id' => $category->id]);
        Post::factory()->count(2)->published()->create();

        $response = $this->getJson("/api/v1/posts?filter[category_id]={$category->id}");

        $response->assertOk()
            ->assertJsonCount(3, 'data');
    }

    public function test_can_sort_posts_by_date(): void
    {
        $oldPost = Post::factory()->published()->create([
            'published_at' => now()->subDays(5),
        ]);
        $newPost = Post::factory()->published()->create([
            'published_at' => now(),
        ]);

        $response = $this->getJson('/api/v1/posts?sort=-published_at');

        $response->assertOk()
            ->assertJsonPath('data.0.id', $newPost->id)
            ->assertJsonPath('data.1.id', $oldPost->id);
    }

    public function test_can_include_relationships(): void
    {
        Post::factory()->published()->create();

        $response = $this->getJson('/api/v1/posts?include=user,category');

        $response->assertOk()
            ->assertJsonStructure([
                'data' => [
                    '*' => [
                        'relationships' => ['author', 'category'],
                    ],
                ],
            ]);
    }

    // ─────────────────────────────────────────────────────────────
    // SHOW TESTS
    // ─────────────────────────────────────────────────────────────

    public function test_can_get_single_post(): void
    {
        $post = Post::factory()->published()->create();

        $response = $this->getJson("/api/v1/posts/{$post->slug}");

        $response->assertOk()
            ->assertJsonPath('data.id', $post->id)
            ->assertJsonPath('data.attributes.title', $post->title)
            ->assertJsonStructure([
                'data' => [
                    'attributes' => ['content'], // Full content on single
                ],
            ]);
    }

    public function test_returns_404_for_nonexistent_post(): void
    {
        $response = $this->getJson('/api/v1/posts/nonexistent-slug');

        $response->assertNotFound()
            ->assertJson([
                'success' => false,
                'message' => 'Resource not found.',
            ]);
    }

    public function test_returns_404_for_draft_post_when_unauthenticated(): void
    {
        $post = Post::factory()->draft()->create();

        $response = $this->getJson("/api/v1/posts/{$post->slug}");

        $response->assertNotFound();
    }

    // ─────────────────────────────────────────────────────────────
    // STORE TESTS
    // ─────────────────────────────────────────────────────────────

    public function test_authenticated_user_can_create_post(): void
    {
        $user = User::factory()->create();
        $category = Category::factory()->create();
        Sanctum::actingAs($user);

        $postData = [
            'title' => 'My New Post',
            'content' => str_repeat('This is the content. ', 20),
            'category_id' => $category->id,
        ];

        $response = $this->postJson('/api/v1/posts', $postData);

        $response->assertCreated()
            ->assertJsonPath('data.attributes.title', 'My New Post')
            ->assertJsonPath('data.attributes.status', 'draft');

        $this->assertDatabaseHas('posts', [
            'title' => 'My New Post',
            'user_id' => $user->id,
            'status' => PostStatus::Draft,
        ]);
    }

    public function test_unauthenticated_user_cannot_create_post(): void
    {
        $response = $this->postJson('/api/v1/posts', [
            'title' => 'Test',
            'content' => 'Content',
        ]);

        $response->assertUnauthorized();
    }

    public function test_validation_errors_are_returned(): void
    {
        Sanctum::actingAs(User::factory()->create());

        $response = $this->postJson('/api/v1/posts', []);

        $response->assertUnprocessable()
            ->assertJsonValidationErrors(['title', 'content', 'category_id'])
            ->assertJsonStructure([
                'message',
                'errors' => ['title', 'content', 'category_id'],
            ]);
    }

    public function test_content_must_be_at_least_100_characters(): void
    {
        Sanctum::actingAs(User::factory()->create());

        $response = $this->postJson('/api/v1/posts', [
            'title' => 'Test',
            'content' => 'Too short',
            'category_id' => Category::factory()->create()->id,
        ]);

        $response->assertUnprocessable()
            ->assertJsonValidationErrors(['content']);
    }

    // ─────────────────────────────────────────────────────────────
    // UPDATE TESTS
    // ─────────────────────────────────────────────────────────────

    public function test_user_can_update_own_post(): void
    {
        $user = User::factory()->create();
        $post = Post::factory()->create(['user_id' => $user->id]);
        Sanctum::actingAs($user);

        $response = $this->putJson("/api/v1/posts/{$post->id}", [
            'title' => 'Updated Title',
        ]);

        $response->assertOk()
            ->assertJsonPath('data.attributes.title', 'Updated Title');

        $this->assertDatabaseHas('posts', [
            'id' => $post->id,
            'title' => 'Updated Title',
        ]);
    }

    public function test_user_cannot_update_others_post(): void
    {
        $otherUser = User::factory()->create();
        $post = Post::factory()->create(['user_id' => $otherUser->id]);
        Sanctum::actingAs(User::factory()->create());

        $response = $this->putJson("/api/v1/posts/{$post->id}", [
            'title' => 'Hacked Title',
        ]);

        $response->assertForbidden();
    }

    // ─────────────────────────────────────────────────────────────
    // DELETE TESTS
    // ─────────────────────────────────────────────────────────────

    public function test_user_can_delete_own_post(): void
    {
        $user = User::factory()->create();
        $post = Post::factory()->create(['user_id' => $user->id]);
        Sanctum::actingAs($user);

        $response = $this->deleteJson("/api/v1/posts/{$post->id}");

        $response->assertNoContent();
        $this->assertSoftDeleted('posts', ['id' => $post->id]);
    }

    // ─────────────────────────────────────────────────────────────
    // CUSTOM ACTION TESTS
    // ─────────────────────────────────────────────────────────────

    public function test_user_can_publish_own_draft_post(): void
    {
        $user = User::factory()->create();
        $post = Post::factory()->draft()->create(['user_id' => $user->id]);
        Sanctum::actingAs($user);

        $response = $this->postJson("/api/v1/posts/{$post->id}/publish");

        $response->assertOk()
            ->assertJsonPath('data.attributes.status', 'published');

        $this->assertDatabaseHas('posts', [
            'id' => $post->id,
            'status' => PostStatus::Published,
        ]);
    }
}
```

## Unit Tests

### Model Test

```php
<?php

namespace Tests\Unit\Models;

use App\Enums\PostStatus;
use App\Models\Post;
use App\Models\User;
use App\Models\Category;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class PostTest extends TestCase
{
    use RefreshDatabase;

    public function test_it_belongs_to_a_user(): void
    {
        $post = Post::factory()->create();

        $this->assertInstanceOf(User::class, $post->user);
    }

    public function test_it_belongs_to_a_category(): void
    {
        $post = Post::factory()->create();

        $this->assertInstanceOf(Category::class, $post->category);
    }

    public function test_published_scope_returns_only_published_posts(): void
    {
        Post::factory()->count(3)->published()->create();
        Post::factory()->count(2)->draft()->create();

        $publishedPosts = Post::published()->get();

        $this->assertCount(3, $publishedPosts);
        $publishedPosts->each(function ($post) {
            $this->assertEquals(PostStatus::Published, $post->status);
        });
    }

    public function test_excerpt_accessor_truncates_content(): void
    {
        $post = Post::factory()->create([
            'content' => str_repeat('Word ', 100),
            'excerpt' => null,
        ]);

        $this->assertTrue(strlen($post->excerpt) <= 153); // 150 + '...'
    }

    public function test_read_time_accessor_calculates_correctly(): void
    {
        $post = Post::factory()->create([
            'content' => str_repeat('word ', 400), // 400 words
        ]);

        $this->assertEquals(2, $post->read_time); // 400/200 = 2 minutes
    }

    public function test_publish_method_updates_status_and_date(): void
    {
        $post = Post::factory()->draft()->create();

        $this->assertNull($post->published_at);

        $post->publish();

        $this->assertEquals(PostStatus::Published, $post->status);
        $this->assertNotNull($post->published_at);
    }

    public function test_is_published_returns_correct_value(): void
    {
        $draftPost = Post::factory()->draft()->create();
        $publishedPost = Post::factory()->published()->create();
        $futurePost = Post::factory()->create([
            'status' => PostStatus::Published,
            'published_at' => now()->addDay(),
        ]);

        $this->assertFalse($draftPost->isPublished());
        $this->assertTrue($publishedPost->isPublished());
        $this->assertFalse($futurePost->isPublished());
    }
}
```

### Service Test

```php
<?php

namespace Tests\Unit\Services;

use App\DTOs\CreatePostDTO;
use App\Events\PostCreated;
use App\Models\Category;
use App\Models\Post;
use App\Models\User;
use App\Repositories\PostRepository;
use App\Services\PostService;
use App\Services\SlugGenerator;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Event;
use Mockery;
use Tests\TestCase;

class PostServiceTest extends TestCase
{
    use RefreshDatabase;

    private PostService $service;

    protected function setUp(): void
    {
        parent::setUp();

        $this->service = app(PostService::class);
    }

    public function test_create_generates_slug_and_dispatches_event(): void
    {
        Event::fake([PostCreated::class]);

        $user = User::factory()->create();
        $category = Category::factory()->create();

        $post = $this->service->create($user, [
            'title' => 'My Test Post',
            'content' => str_repeat('Content ', 50),
            'category_id' => $category->id,
        ]);

        $this->assertEquals('my-test-post', $post->slug);
        $this->assertEquals($user->id, $post->user_id);

        Event::assertDispatched(PostCreated::class, function ($event) use ($post) {
            return $event->post->id === $post->id;
        });
    }

    public function test_create_handles_duplicate_slugs(): void
    {
        $user = User::factory()->create();
        $category = Category::factory()->create();

        Post::factory()->create(['slug' => 'my-post']);

        $post = $this->service->create($user, [
            'title' => 'My Post',
            'content' => str_repeat('Content ', 50),
            'category_id' => $category->id,
        ]);

        $this->assertNotEquals('my-post', $post->slug);
        $this->assertStringStartsWith('my-post-', $post->slug);
    }

    public function test_publish_throws_exception_if_already_published(): void
    {
        $post = Post::factory()->published()->create();

        $this->expectException(\App\Exceptions\PostAlreadyPublishedException::class);

        $this->service->publish($post);
    }
}
```

## Model Factories

```php
<?php

namespace Database\Factories;

use App\Enums\PostStatus;
use App\Models\Category;
use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Str;

class PostFactory extends Factory
{
    public function definition(): array
    {
        $title = $this->faker->sentence();

        return [
            'user_id' => User::factory(),
            'category_id' => Category::factory(),
            'title' => $title,
            'slug' => Str::slug($title),
            'content' => $this->faker->paragraphs(5, true),
            'excerpt' => $this->faker->paragraph(),
            'status' => PostStatus::Draft,
            'published_at' => null,
        ];
    }

    /**
     * Published state
     */
    public function published(): static
    {
        return $this->state(fn (array $attributes) => [
            'status' => PostStatus::Published,
            'published_at' => $this->faker->dateTimeBetween('-1 month', 'now'),
        ]);
    }

    /**
     * Draft state
     */
    public function draft(): static
    {
        return $this->state(fn (array $attributes) => [
            'status' => PostStatus::Draft,
            'published_at' => null,
        ]);
    }

    /**
     * Scheduled for future publication
     */
    public function scheduled(): static
    {
        return $this->state(fn (array $attributes) => [
            'status' => PostStatus::Published,
            'published_at' => $this->faker->dateTimeBetween('+1 day', '+1 month'),
        ]);
    }

    /**
     * With specific user
     */
    public function forUser(User $user): static
    {
        return $this->state(fn (array $attributes) => [
            'user_id' => $user->id,
        ]);
    }
}
```

## Database Testing

### Using Transactions

```php
use Illuminate\Foundation\Testing\RefreshDatabase;

class MyTest extends TestCase
{
    use RefreshDatabase; // Wraps each test in a transaction
}
```

### Seeding in Tests

```php
public function test_with_seeded_data(): void
{
    $this->seed(CategorySeeder::class);

    $response = $this->getJson('/api/v1/categories');

    $response->assertOk();
}
```

### Asserting Database State

```php
// Assert record exists
$this->assertDatabaseHas('posts', [
    'title' => 'My Post',
    'user_id' => $user->id,
]);

// Assert record doesn't exist
$this->assertDatabaseMissing('posts', [
    'title' => 'Deleted Post',
]);

// Assert soft deleted
$this->assertSoftDeleted('posts', [
    'id' => $post->id,
]);

// Assert exact count
$this->assertDatabaseCount('posts', 5);
```

## HTTP Testing Helpers

```php
// JSON requests
$this->getJson('/api/v1/posts');
$this->postJson('/api/v1/posts', $data);
$this->putJson('/api/v1/posts/1', $data);
$this->patchJson('/api/v1/posts/1', $data);
$this->deleteJson('/api/v1/posts/1');

// With headers
$this->withHeaders([
    'Accept' => 'application/json',
    'X-Custom-Header' => 'value',
])->getJson('/api/v1/posts');

// With token
$this->withToken($token)->getJson('/api/v1/posts');

// Response assertions
$response->assertOk();                    // 200
$response->assertCreated();               // 201
$response->assertNoContent();             // 204
$response->assertUnauthorized();          // 401
$response->assertForbidden();             // 403
$response->assertNotFound();              // 404
$response->assertUnprocessable();         // 422

// JSON assertions
$response->assertJson(['key' => 'value']);
$response->assertJsonPath('data.id', 1);
$response->assertJsonCount(5, 'data');
$response->assertJsonStructure(['data' => ['id', 'type']]);
$response->assertJsonValidationErrors(['email']);
$response->assertJsonMissingValidationErrors(['name']);
```

## Mocking

### Mocking Services

```php
public function test_with_mocked_service(): void
{
    $mockService = Mockery::mock(ExternalService::class);
    $mockService->shouldReceive('process')
        ->once()
        ->with('input')
        ->andReturn('output');

    $this->app->instance(ExternalService::class, $mockService);

    // Test code that uses ExternalService
}
```

### Faking Facades

```php
// Events
Event::fake();
// ... code
Event::assertDispatched(OrderShipped::class);

// Notifications
Notification::fake();
// ... code
Notification::assertSentTo($user, WelcomeNotification::class);

// Mail
Mail::fake();
// ... code
Mail::assertSent(WelcomeMail::class);

// Queue
Queue::fake();
// ... code
Queue::assertPushed(ProcessPodcast::class);

// Storage
Storage::fake('s3');
// ... code
Storage::disk('s3')->assertExists('file.jpg');

// HTTP
Http::fake([
    'api.example.com/*' => Http::response(['data' => 'value'], 200),
]);
// ... code
Http::assertSent(function ($request) {
    return $request->url() === 'https://api.example.com/endpoint';
});
```

## Test Traits

```php
<?php

namespace Tests\Traits;

use App\Models\User;
use Laravel\Sanctum\Sanctum;

trait AuthenticatesUsers
{
    protected function loginAs(User $user): self
    {
        Sanctum::actingAs($user);
        return $this;
    }

    protected function loginAsAdmin(): User
    {
        $admin = User::factory()->admin()->create();
        Sanctum::actingAs($admin);
        return $admin;
    }

    protected function loginAsNewUser(array $attributes = []): User
    {
        $user = User::factory()->create($attributes);
        Sanctum::actingAs($user);
        return $user;
    }
}
```

## Running Tests

```bash
# Run all tests
php artisan test

# Run with coverage
php artisan test --coverage

# Run specific test file
php artisan test tests/Feature/Api/V1/PostControllerTest.php

# Run specific test method
php artisan test --filter test_can_create_post

# Run tests in parallel
php artisan test --parallel

# Run with verbose output
php artisan test -v

# Stop on first failure
php artisan test --stop-on-failure
```

## Coverage Targets

| Type | Target |
|------|--------|
| Critical business logic | 100% |
| API endpoints | 90%+ |
| Services | 85%+ |
| Models | 80%+ |
| Overall | 80%+ |
