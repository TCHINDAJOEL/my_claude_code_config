# Laravel Security Rules

## Mandatory Security Checks

Before ANY commit:
- [ ] No hardcoded credentials
- [ ] Mass assignment protection configured
- [ ] SQL injection prevention verified
- [ ] XSS prevention checked
- [ ] CSRF protection enabled
- [ ] Authorization implemented
- [ ] Input validation in Form Requests
- [ ] Rate limiting on endpoints

## Mass Assignment Protection

```php
// REQUIRED - Explicit $fillable
protected $fillable = ['name', 'email', 'password'];

// FORBIDDEN - Empty $guarded
protected $guarded = []; // NEVER DO THIS

// ACCEPTABLE - Explicit $guarded (less preferred)
protected $guarded = ['id', 'is_admin'];
```

## SQL Injection Prevention

```php
// FORBIDDEN - Raw SQL with variables
DB::select("SELECT * FROM users WHERE email = '$email'");

// REQUIRED - Parameterized queries
DB::select("SELECT * FROM users WHERE email = ?", [$email]);

// PREFERRED - Eloquent
User::where('email', $email)->first();

// SAFE - Named bindings
DB::select("SELECT * FROM users WHERE email = :email", ['email' => $email]);
```

## XSS Prevention

```php
// DEFAULT - Escaped output (SAFE)
{{ $user->name }}
{{ $user->bio }}

// DANGEROUS - Raw output (use only for trusted HTML)
{!! $trustedHtml !!}

// REQUIRED - Sanitize before raw output
{!! clean($user->bio) !!}  // Use HTML Purifier
```

## Input Validation

```php
// REQUIRED - Form Request validation
class StoreUserRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'email' => ['required', 'email', 'unique:users'],
            'password' => ['required', 'min:8', 'confirmed'],
            'name' => ['required', 'string', 'max:255'],
        ];
    }
}

// FORBIDDEN - Direct request access without validation
User::create($request->all());

// REQUIRED - Use validated data only
User::create($request->validated());
```

## Authorization

```php
// REQUIRED - Use Policies for resource authorization
class PostPolicy
{
    public function update(User $user, Post $post): bool
    {
        return $user->id === $post->user_id;
    }
}

// In Controller
public function update(UpdatePostRequest $request, Post $post)
{
    $this->authorize('update', $post);
    // ...
}

// Or in Form Request
public function authorize(): bool
{
    return $this->user()->can('update', $this->route('post'));
}
```

## Authentication

```php
// REQUIRED - Hash passwords
$user->password = Hash::make($password);

// REQUIRED - Use Sanctum for API authentication
Route::middleware('auth:sanctum')->group(function () {
    // Protected routes
});

// FORBIDDEN - Plain text passwords
$user->password = $password;
```

## CSRF Protection

```php
// ENABLED BY DEFAULT for web routes
// API routes exempt (use Sanctum tokens instead)

// For SPA with cookies
Sanctum::actingAs($user, ['*']);
```

## Rate Limiting

```php
// REQUIRED - Rate limit auth endpoints
RateLimiter::for('auth', function (Request $request) {
    return Limit::perMinute(5)->by($request->ip());
});

// REQUIRED - Rate limit API endpoints
RateLimiter::for('api', function (Request $request) {
    return Limit::perMinute(60)->by($request->user()?->id ?: $request->ip());
});
```

## Secret Management

```php
// FORBIDDEN - Hardcoded secrets
$apiKey = 'sk-abc123...';

// REQUIRED - Environment variables
$apiKey = env('API_KEY');

// PREFERRED - Config with env
$apiKey = config('services.api.key');

// REQUIRED - Fail if missing critical secrets
$apiKey = config('services.api.key') ?? throw new RuntimeException('API key not configured');
```

## File Upload Security

```php
// REQUIRED - Validate file types
$request->validate([
    'avatar' => ['required', 'image', 'mimes:jpg,png', 'max:2048'],
]);

// REQUIRED - Store outside public directory or use signed URLs
$path = $request->file('document')->store('documents', 's3');

// FORBIDDEN - Trusting user-provided filenames
$filename = $request->file('upload')->getClientOriginalName();
```

## Security Response Protocol

If security issue found:
1. STOP immediately
2. Use **laravel-reviewer** agent for full audit
3. Fix CRITICAL issues before continuing
4. Rotate any exposed secrets
5. Review logs for exploitation attempts
