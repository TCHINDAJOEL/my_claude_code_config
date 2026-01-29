---
description: Create and run Laravel migrations safely. Includes schema design, indexes, foreign keys, and rollback strategies.
---

# Laravel Migration Command

This command helps create and manage Laravel database migrations following best practices.

## What This Command Does

1. **Analyze requirements**: Understand the data model needed
2. **Design schema**: Define columns, types, indexes, constraints
3. **Create migration**: Generate migration file with up() and down()
4. **Run migration**: Execute and verify
5. **Create/update model**: Ensure model reflects schema

## When to Use

Use `/laravel-migrate` when:
- Creating new database tables
- Modifying existing table structure
- Adding indexes for performance
- Setting up foreign key relationships
- Renaming columns or tables

## Migration Process

```
DESIGN  → Plan schema and relationships
CREATE  → Generate migration file
REVIEW  → Check for issues
RUN     → Execute migration
VERIFY  → Confirm changes applied
```

## Example Session: Create Posts Table

```text
User: /laravel-migrate I need a posts table with title, content, status, and user relationship

Agent:
# Migration Session: Posts Table

## Step 1: Analyze Requirements

- Posts belong to Users (foreign key)
- Posts have title (string), content (text), status (enum)
- Need timestamps and soft deletes
- Status can be: draft, published, archived
- Need indexes for common queries

## Step 2: Create Migration

```bash
php artisan make:migration create_posts_table
```

```php
// database/migrations/2024_01_15_000000_create_posts_table.php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('posts', function (Blueprint $table) {
            // Primary key
            $table->id();

            // Foreign keys
            $table->foreignId('user_id')
                ->constrained()
                ->cascadeOnDelete();

            $table->foreignId('category_id')
                ->nullable()
                ->constrained()
                ->nullOnDelete();

            // Content fields
            $table->string('title');
            $table->string('slug')->unique();
            $table->text('content');
            $table->string('excerpt', 500)->nullable();

            // Status
            $table->enum('status', ['draft', 'published', 'archived'])
                ->default('draft');

            // Dates
            $table->timestamp('published_at')->nullable();
            $table->timestamps();
            $table->softDeletes();

            // Indexes for common queries
            $table->index('status');
            $table->index('published_at');
            $table->index(['user_id', 'status']);
            $table->index(['status', 'published_at']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('posts');
    }
};
```

## Step 3: Run Migration

```bash
php artisan migrate
```

Output:
```
INFO  Running migrations.

2024_01_15_000000_create_posts_table .... 45ms DONE
```

## Step 4: Update/Create Model

```php
// app/Models/Post.php
<?php

namespace App\Models;

use App\Enums\PostStatus;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\SoftDeletes;

class Post extends Model
{
    use HasFactory, SoftDeletes;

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

    protected $casts = [
        'status' => PostStatus::class,
        'published_at' => 'datetime',
    ];

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }

    public function category(): BelongsTo
    {
        return $this->belongsTo(Category::class);
    }
}
```

## Step 5: Create Enum

```php
// app/Enums/PostStatus.php
<?php

namespace App\Enums;

enum PostStatus: string
{
    case Draft = 'draft';
    case Published = 'published';
    case Archived = 'archived';
}
```

## Migration Complete!
```

## Column Types Reference

### Strings
```php
$table->string('name');           // VARCHAR(255)
$table->string('name', 100);      // VARCHAR(100)
$table->text('description');      // TEXT
$table->mediumText('content');    // MEDIUMTEXT
$table->longText('body');         // LONGTEXT
$table->char('code', 2);          // CHAR(2)
```

### Numbers
```php
$table->integer('count');         // INTEGER
$table->bigInteger('views');      // BIGINT
$table->unsignedInteger('qty');   // UNSIGNED INTEGER
$table->decimal('price', 8, 2);   // DECIMAL(8,2)
$table->float('rate');            // FLOAT
$table->boolean('active');        // BOOLEAN
```

### Dates
```php
$table->date('birth_date');
$table->dateTime('created_at');
$table->timestamp('published_at');
$table->time('start_time');
$table->year('year');
$table->timestamps();             // created_at, updated_at
$table->softDeletes();            // deleted_at
```

### Special
```php
$table->id();                     // BIGINT UNSIGNED AUTO_INCREMENT
$table->uuid('id')->primary();    // UUID primary key
$table->json('metadata');         // JSON
$table->enum('status', ['a', 'b']);
$table->ipAddress('visitor_ip');
$table->macAddress('device');
```

## Foreign Keys

```php
// Simple foreign key
$table->foreignId('user_id')->constrained();

// With explicit table
$table->foreignId('author_id')->constrained('users');

// With actions
$table->foreignId('user_id')
    ->constrained()
    ->cascadeOnDelete()    // DELETE CASCADE
    ->cascadeOnUpdate();   // UPDATE CASCADE

// Nullable foreign key
$table->foreignId('category_id')
    ->nullable()
    ->constrained()
    ->nullOnDelete();      // SET NULL on delete

// Traditional syntax
$table->unsignedBigInteger('user_id');
$table->foreign('user_id')
    ->references('id')
    ->on('users')
    ->onDelete('cascade');
```

## Indexes

```php
// Single column
$table->index('email');
$table->unique('slug');

// Composite index
$table->index(['user_id', 'status']);
$table->unique(['user_id', 'slug']);

// Named index
$table->index('email', 'posts_email_index');

// Full-text (MySQL)
$table->fullText('content');
```

## Modifying Tables

```php
// Add column
Schema::table('posts', function (Blueprint $table) {
    $table->string('subtitle')->nullable()->after('title');
});

// Rename column
Schema::table('posts', function (Blueprint $table) {
    $table->renameColumn('body', 'content');
});

// Change column type
Schema::table('posts', function (Blueprint $table) {
    $table->text('excerpt')->change();
});

// Drop column
Schema::table('posts', function (Blueprint $table) {
    $table->dropColumn('subtitle');
});

// Drop foreign key
Schema::table('posts', function (Blueprint $table) {
    $table->dropForeign(['user_id']);
});

// Drop index
Schema::table('posts', function (Blueprint $table) {
    $table->dropIndex(['email']);
});
```

## Migration Commands

```bash
# Run migrations
php artisan migrate

# Rollback last batch
php artisan migrate:rollback

# Rollback specific steps
php artisan migrate:rollback --step=3

# Rollback all
php artisan migrate:reset

# Rollback and re-run
php artisan migrate:refresh

# Fresh (drop all tables + migrate)
php artisan migrate:fresh

# With seeding
php artisan migrate:fresh --seed

# Check status
php artisan migrate:status

# Generate SQL without running
php artisan migrate --pretend
```

## Best Practices

### DO
- Always include `down()` method for rollback
- Add indexes on foreign keys and frequently queried columns
- Use `foreignId()` helper for foreign keys
- Use enums or check constraints for fixed values
- Add `nullable()` before `constrained()` for optional relationships
- Keep migrations atomic (one change per migration)

### DON'T
- Use `Model::all()` in migrations (use DB facade)
- Forget to add indexes on foreign keys
- Use `$table->increments()` (use `$table->id()`)
- Delete migrations that have been run in production
- Put business logic in migrations

## Related Commands

- `/laravel-test` - Write tests for new models
- `/laravel-model` - Generate model with relationships
- `/laravel-review` - Review migration for issues

## Related Skills

- `skills/laravel-patterns/`
