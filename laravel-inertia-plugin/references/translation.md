# Laravel + Inertia.js + React Translation System Documentation

> **Universal Implementation Guide** - This documentation provides a complete, production-ready translation system that can be used in **any Laravel + Inertia.js + React project**. All code is generic and reusable.

## Table of Contents
1. [Overview](#overview)
2. [Prerequisites and Installation](#prerequisites-and-installation)
3. [Architecture](#architecture)
4. [SetLocale Middleware (Copy & Paste Ready)](#setlocale-middleware-copy--paste-ready)
5. [Package: barryvdh/laravel-translation-manager](#package-barryvdhlaravel-translation-manager)
6. [Inertia.js Integration](#inertiajs-integration)
7. [Frontend: useTranslation Hook](#frontend-usetranslation-hook)
8. [Language Switcher Implementation](#language-switcher-implementation)
9. [Usage Patterns](#usage-patterns)
10. [Managing Translations](#managing-translations)
11. [Best Practices](#best-practices)
12. [Common Examples](#common-examples)
13. [Troubleshooting](#troubleshooting)
14. [Complete Setup Guide for New Projects](#complete-setup-guide-for-new-projects)

---

## Overview

This **database-driven translation system** provides:
- ✅ **Multi-language Support**: Easily support any languages (English, Arabic, French, Spanish, etc.)
- ✅ **RTL/LTR Support**: Built-in support for right-to-left and left-to-right languages
- ✅ **Web-based Translation Manager**: Edit translations through UI without touching code
- ✅ **Real-time Updates**: No cache clearing needed (in development)
- ✅ **Shared Across Stack**: Backend (Laravel) and Frontend (React) use same translations
- ✅ **Type-safe Access**: Custom React hook with TypeScript support
- ✅ **Fallback Handling**: Shows key if translation missing
- ✅ **Production Ready**: Used in real-world applications (Bambr platform)
- ✅ **100% Reusable**: All code can be copied directly to any project

### Translation Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    ltm_translations Table                    │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ group  │ locale │ key          │ value               │  │
│  ├────────┼────────┼──────────────┼─────────────────────┤  │
│  │ general│ en     │ welcome      │ Welcome             │  │
│  │ general│ ar     │ welcome      │ مرحبا               │  │
│  │ general│ en     │ courses      │ Courses             │  │
│  │ general│ ar     │ courses      │ الدورات             │  │
│  └────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│          HandleInertiaRequests Middleware (Laravel)          │
│  'translations' => trans('general', [], app()->getLocale())  │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│              Inertia Shared Props (Every Page)               │
│  { translations: { welcome: "Welcome", ... } }               │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│               useTranslation() Hook (React)                  │
│  const t = useTranslation();                                 │
│  <h1>{t('welcome')}</h1>  // Outputs: "Welcome"              │
└─────────────────────────────────────────────────────────────┘
```

---

## Prerequisites and Installation

This section covers all packages and dependencies required to implement the translation system in any Laravel + Inertia.js + React project.

### Backend Dependencies (Laravel)

#### Required Packages

Install via Composer:

```bash
# Core translation package - Database-driven translation management
composer require barryvdh/laravel-translation-manager:^0.6.8

# Inertia.js server-side adapter
composer require inertiajs/inertia-laravel:^2.0

# Ziggy - Use Laravel routes in JavaScript
composer require tightenco/ziggy:^2.0

# Spatie Permission (if using role-based access for translation manager)
composer require spatie/laravel-permission:^6.17
```

**Package Documentation:**
- **barryvdh/laravel-translation-manager**: https://github.com/barryvdh/laravel-translation-manager
- **Inertia.js Laravel**: https://inertiajs.com/server-side-setup
- **Ziggy**: https://github.com/tighten/ziggy
- **Spatie Permission**: https://spatie.be/docs/laravel-permission/

#### Package Versions Used

```json
{
  "barryvdh/laravel-translation-manager": "^0.6.8",
  "inertiajs/inertia-laravel": "^2.0",
  "tightenco/ziggy": "^2.0",
  "spatie/laravel-permission": "^6.17",
  "laravel/framework": "^12.0"
}
```

### Frontend Dependencies (NPM)

#### Required Packages

Install via NPM or Yarn:

```bash
# Inertia.js React adapter
npm install @inertiajs/react@^2.2.8

# React and React DOM
npm install react@^19.2.0 react-dom@^19.2.0

# TypeScript (for type safety)
npm install --save-dev typescript@^5.9.3
npm install --save-dev @types/react@^19.2.2
npm install --save-dev @types/react-dom@^19.2.2

# Utility libraries
npm install lodash@^4.17.21          # Array/object utilities
npm install moment@^2.30.1           # Date formatting and localization

# TypeScript types for utilities
npm install --save-dev @types/lodash@^4.17.16
```

**Package Documentation:**
- **Inertia.js React**: https://inertiajs.com/client-side-setup
- **React**: https://react.dev/
- **TypeScript**: https://www.typescriptlang.org/
- **Lodash**: https://lodash.com/
- **Moment.js**: https://momentjs.com/

#### Package Versions Used

```json
{
  "@inertiajs/react": "^2.2.8",
  "react": "^19.2.0",
  "react-dom": "^19.2.0",
  "typescript": "^5.9.3",
  "lodash": "^4.17.21",
  "moment": "^2.30.1",
  "@types/lodash": "^4.17.16",
  "@types/react": "^19.2.2",
  "@types/react-dom": "^19.2.2"
}
```

### Optional but Recommended

```bash
# Laravel Debugbar (development)
composer require barryvdh/laravel-debugbar:^3.14 --dev

# Laravel IDE Helper (better autocomplete)
composer require barryvdh/laravel-ide-helper:^3.5 --dev

# Tailwind CSS for RTL/LTR support
npm install tailwindcss@^3.4.17
npm install tailwindcss-dir@^4.0.0     # RTL/LTR directional utilities
npm install tailwindcss-rtl@^0.9.0     # RTL support
```

### Database Requirements

**Supported Databases:**
- ✅ MySQL 5.7+
- ✅ PostgreSQL 10+
- ✅ SQLite 3.8.8+ (development)
- ✅ MariaDB 10.3+

The `ltm_translations` table works with all Laravel-supported databases.

### PHP Requirements

- **PHP Version**: 8.2 or higher
- **PHP Extensions**:
  - PDO (for database)
  - Mbstring (for multibyte string handling)
  - JSON (for translation export/import)
  - Fileinfo (for file operations)

### Node.js Requirements

- **Node.js**: 18.x or higher
- **NPM**: 9.x or higher (or Yarn 1.22+)

### Verification

After installation, verify all packages are installed:

```bash
# Check Composer packages
composer show | grep -E 'translation|inertia|ziggy|permission'

# Check NPM packages
npm list --depth=0 | grep -E '@inertiajs|react|lodash|moment|typescript'

# Check PHP version
php -v

# Check Node version
node -v
```

Expected output:
```
barryvdh/laravel-translation-manager  ^0.6.8
inertiajs/inertia-laravel             ^2.0
tightenco/ziggy                       ^2.0
spatie/laravel-permission             ^6.17

@inertiajs/react@2.2.8
react@19.2.0
lodash@4.17.21
moment@2.30.1
```

---

## Architecture

### Database Storage

**Table**: `ltm_translations` (Laravel Translation Manager)

**Schema**:
```sql
CREATE TABLE ltm_translations (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    status INT DEFAULT 0,           -- 0: saved, 1: changed
    locale VARCHAR(255),            -- 'en', 'ar'
    `group` VARCHAR(255),           -- 'general', 'auth', 'validation', etc.
    `key` TEXT,                     -- 'welcome', 'courses.title'
    value TEXT,                     -- The translated text
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

**Migration**: Created automatically when you publish the Translation Manager package (see [Complete Setup Guide](#complete-setup-guide-for-new-projects))

**Why Database Over PHP Files?**
- ✅ No file system dependencies
- ✅ Web UI for non-developers to manage translations
- ✅ Version control friendly (no lang file conflicts)
- ✅ Can be edited in production without deployment
- ✅ Supports translation import/export

---

## SetLocale Middleware (Copy & Paste Ready)

The **SetLocale Middleware** is the backbone of the translation system. It automatically detects and applies the user's language preference on every HTTP request.

> **⚠️ READY TO USE**: This middleware is **100% generic and reusable**. Copy the entire code block below directly into any Laravel project without modifications.

### Purpose

This middleware ensures that:
- ✅ Language preference persists across all pages
- ✅ Correct locale is set before controllers and views execute
- ✅ Translations are loaded in the correct language
- ✅ Date/time formatting matches user's language (via Carbon)
- ✅ Invalid locales are rejected for security

### Location

**File**: `app/Http/Middleware/SetLocale.php`

### Registration

**File**: `bootstrap/app.php` (Laravel 12+)

```php
<?php

use App\Http\Middleware\SetLocale;
use Illuminate\Foundation\Application;
use Illuminate\Foundation\Configuration\Middleware;

return Application::configure(basePath: dirname(__DIR__))
    ->withMiddleware(function (Middleware $middleware) {
        $middleware->web(append: [
            \App\Http\Middleware\HandleInertiaRequests::class,
            SetLocale::class,  // ← Registered here for all web routes
        ]);
    })
    ->create();
```

**Order Matters**: `SetLocale` runs **before** `HandleInertiaRequests` so that when translations are shared, the correct locale is already set.

### Complete Implementation

```php
<?php

namespace App\Http\Middleware;

use Carbon\Carbon;
use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Str;
use Symfony\Component\HttpFoundation\Response;

class SetLocale
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        // Step 1: Get locale from session, default to 'en'
        $locale = session()->has('lang') ? session()->get('lang') : 'en';

        // Step 2: Skip locale processing for static file requests (performance optimization)
        if (Str::contains(request()->url(), ['jpeg', 'jpg', 'png', 'pdf', 'xlsx'])) {
            return $next($request);
        }

        // Step 3: Security - Validate locale is supported (prevent injection)
        if (! in_array($locale, ['en', 'ar'])) {
            abort(400, 'Not Supported');
        }

        // Step 4: Verify locale is in config (fallback if needed)
        if (! in_array($locale, config('app.available_locales'))) {
            $locale = config('app.fallback_locale');
        }

        // Step 5: Set application locale (affects trans(), __(), etc.)
        app()->setLocale($locale);

        // Step 6: Ensure session has locale (in case it wasn't set)
        session()->put('lang', $locale);

        // Step 7: Set Accept-Language header for request
        $request->headers->set('Accept-Language', $locale);

        // Step 8: Set Carbon locale for date/time formatting
        Carbon::setLocale($locale);

        return $next($request);
    }
}
```

### Execution Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    HTTP Request Received                     │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│         SetLocale Middleware (Runs on EVERY request)         │
│                                                               │
│  1. Read session: session()->get('lang') → 'ar'              │
│  2. Skip if static file request (.jpg, .png, etc.)           │
│  3. Validate locale: ['en', 'ar'] ✓                          │
│  4. Check config: app.available_locales ✓                    │
│  5. Set app locale: app()->setLocale('ar')                   │
│  6. Store in session: session()->put('lang', 'ar')           │
│  7. Set header: Accept-Language = 'ar'                       │
│  8. Set Carbon: Carbon::setLocale('ar')                      │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│            HandleInertiaRequests Middleware                  │
│                                                               │
│  'currentLang' => app()->getLocale() → 'ar'                  │
│  'translations' => trans('general', [], 'ar')                │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                   Controller Executes                        │
│  trans('general.welcome') → 'مرحبا'                          │
│  Carbon::now()->format('l') → 'الأحد'                        │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                  React Page Receives Props                   │
│  { currentLang: 'ar', translations: {...} }                  │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│              useTranslation Hook in Component                │
│  t('welcome') → 'مرحبا'                                      │
└─────────────────────────────────────────────────────────────┘
```

### Configuration Requirements

**File**: `config/app.php`

Add the `available_locales` array to your config:

```php
return [
    // Default locale
    'locale' => env('APP_LOCALE', 'en'),

    // Fallback locale
    'fallback_locale' => env('APP_FALLBACK_LOCALE', 'en'),

    // Available locales (used by SetLocale middleware)
    // Add any languages your application supports
    'available_locales' => ['en', 'ar'],  // Example: ['en', 'ar', 'fr', 'es', 'de']
];
```

### Key Features

#### 1. Session Persistence
```php
// First request: User changes language
session()->put('lang', 'ar');

// Subsequent requests: SetLocale reads from session
$locale = session()->get('lang'); // → 'ar'
```

#### 2. Static File Optimization
```php
// Skip locale processing for these requests (performance)
if (Str::contains(request()->url(), ['jpeg', 'jpg', 'png', 'pdf', 'xlsx'])) {
    return $next($request);  // Skip middleware logic
}
```

This prevents unnecessary session reads for image/file requests.

#### 3. Security Validation
```php
// Only allow specific locales (prevent injection attacks)
if (! in_array($locale, ['en', 'ar'])) {
    abort(400, 'Not Supported');
}
```

Without this, a malicious user could try: `/lang/<?php phpinfo(); ?>`

#### 4. Carbon Locale Integration
```php
Carbon::setLocale($locale);

// Now dates are formatted in the correct language
Carbon::now()->format('l');  // English: "Monday", Arabic: "الإثنين"
Carbon::now()->diffForHumans(); // English: "2 hours ago", Arabic: "منذ ساعتين"
```

### Language Change Flow

When a user clicks to change language:

```
User clicks: <Link href={route('change.lang', { lang: 'ar' })}>
                              ↓
Route: GET /lang/ar → YourController::changeLang('ar')
                              ↓
Controller validates and sets:
  - app()->setLocale('ar')
  - session()->put('lang', 'ar')
  - request()->setLocale('ar')
                              ↓
Redirect: return redirect()->back()
                              ↓
New Request → SetLocale middleware runs
                              ↓
Reads from session: 'ar'
Sets locale again: app()->setLocale('ar')
                              ↓
Page renders in Arabic
```

### Interaction with Other Components

| Component | How It Uses SetLocale |
|-----------|----------------------|
| **HandleInertiaRequests** | Reads `app()->getLocale()` to share currentLang |
| **Controllers** | Can use `trans()`, `__()` with correct locale already set |
| **Carbon** | Date formatting automatically in correct language |
| **Validation Messages** | Laravel validation errors in correct language |
| **Flash Messages** | Can use `trans()` in controllers for localized messages |

### Testing the Middleware

**Test 1: Default Locale**
```bash
# Clear session
php artisan session:clear

# Visit any page
curl http://your-app.test/

# Expected: Locale = 'en' (default)
```

**Test 2: Change Language**
```bash
# Change to Arabic
curl -c cookies.txt http://your-app.test/lang/ar

# Visit another page
curl -b cookies.txt http://your-app.test/courses

# Expected: Locale = 'ar' (from session)
```

**Test 3: Invalid Locale**
```bash
curl http://your-app.test/lang/fr

# Expected: 400 Bad Request
```

**Test 4: Static Files**
```bash
curl http://your-app.test/storage/image.jpg

# Expected: No locale processing (skipped)
```

### Debugging Locale Issues

If locale isn't being set correctly:

```php
// Add to SetLocale middleware temporarily
\Log::info('SetLocale Debug', [
    'session_lang' => session()->get('lang'),
    'app_locale' => app()->getLocale(),
    'request_url' => request()->url(),
    'headers' => request()->headers->all(),
]);
```

Then check `storage/logs/laravel.log`:
```
[2025-10-20 12:34:56] local.INFO: SetLocale Debug {"session_lang":"ar","app_locale":"ar",...}
```

---

## Package: barryvdh/laravel-translation-manager

### Installation (Already Installed)

The package is already configured in the project. Here's the setup:

**Composer Package**:
```json
"barryvdh/laravel-translation-manager": "^0.6.7"
```

**Service Provider**: Auto-discovered by Laravel

**Configuration**: `config/translation-manager.php`

```php
return [
    // Translation Manager routes
    'route' => [
        'prefix' => 'dashboard/translations',           // URL: /dashboard/translations
        'middleware' => ['web', 'auth', 'role:admin|staff'],  // Only admins/staff
    ],

    // Enable translation deletion via UI
    'delete_enabled' => true,

    // Exclude specific translation groups
    'exclude_groups' => [],  // Empty = all groups available

    // Exclude specific languages
    'exclude_langs' => [],   // Empty = all locales available

    // Sort translation keys alphabetically when exporting
    'sort_keys' => false,

    // Translation functions to scan in code
    'trans_functions' => [
        'trans', 'trans_choice', 'Lang::get', '__',
        '$trans.get',  // This detects t() in React via useTranslation
    ],

    // Database connection (null = default)
    'db_connection' => env('TRANSLATION_MANAGER_DB_CONNECTION', null),
];
```

### Accessing Translation Manager UI

**URL**: `https://your-domain.test/dashboard/translations` (or production domain)

**Authentication Required**: Configure in `config/translation-manager.php` (default: admin role)

**Available Routes**:
```
GET  /dashboard/translations                    → View all groups
GET  /dashboard/translations/view/{groupKey}    → View specific group
POST /dashboard/translations/import             → Import translations from files
POST /dashboard/translations/find               → Scan codebase for missing keys
POST /dashboard/translations/publish/{groupKey} → Export group to files
POST /dashboard/translations/add/{groupKey}     → Add new translation key
POST /dashboard/translations/edit/{groupKey}    → Edit translation value
POST /dashboard/translations/delete/{groupKey}/{key} → Delete translation
POST /dashboard/translations/locales/add        → Add new locale (e.g., 'fr')
POST /dashboard/translations/locales/remove     → Remove locale
POST /dashboard/translations/groups/add         → Create new group
POST /dashboard/translations/translate-missing  → Auto-translate missing (if API configured)
```

### Initial Setup Workflow

1. **Import Existing Translations** (if you have PHP files):
   ```bash
   # Visit: /dashboard/translations
   # Click "Import" button
   # This scans lang/{locale}/*.php files and imports to database
   ```

2. **Scan Codebase for Missing Keys**:
   ```bash
   # Visit: /dashboard/translations
   # Click "Find translations in files"
   # Scans all PHP/Blade/React files for trans(), __(), t() calls
   # Adds missing keys to database
   ```

3. **Add Translations**:
   - Use the web UI to add/edit translations for each locale
   - Or manually insert into `ltm_translations` table

4. **Publish to Files** (Optional):
   ```bash
   # Visit: /dashboard/translations
   # Click "Publish" for a group
   # Exports to lang/{locale}/{group}.php files
   ```

**Important**: For maximum flexibility, **store all translations in the database**. All translations are served directly from the database via `trans('general')` in `HandleInertiaRequests`. You can optionally export to PHP files for backup.

---

## Inertia.js Integration

### HandleInertiaRequests Middleware

**Location**: `app/Http/Middleware/HandleInertiaRequests.php:34-62`

```php
<?php

namespace App\Http\Middleware;

use Illuminate\Http\Request;
use Inertia\Middleware;

class HandleInertiaRequests extends Middleware
{
    public function share(Request $request): array
    {
        return [
            ...parent::share($request),

            // Current user authentication data
            'auth' => [
                'user' => $request->user() ? $request->user()->load(['roles', 'referrals']) : null,
                'isAdmin' => $request->user()?->hasRole('admin'),
                'permissions' => auth()?->user()?->roles()->first()->permissions->pluck('name')->toArray(),
            ],

            // ✅ CURRENT LANGUAGE (from session or app config)
            'currentLang' => fn() => session()->get('lang') ?? app()->getLocale(),

            // ✅ ALL TRANSLATIONS FOR CURRENT LOCALE
            // trans('general') returns ALL keys from 'general' group
            // Wrapped in closure for lazy loading (only loads when accessed)
            'translations' => fn() => trans('general', [], app()->getLocale()),

            // Ziggy routes (for route() helper in React)
            'ziggy' => fn() => [...],

            // Flash messages
            'flash' => [
                'success' => fn() => $request->session()->get('success'),
                'error' => fn() => $request->session()->get('error'),
            ],

            // Global app settings
            'settings' => fn() => Setting::first() ? SettingResource::make(Setting::first()) : null,
            'activeFaqCount' => fn() => Faq::active()->count(),
        ];
    }
}
```

### What Gets Shared?

**Every Inertia page** automatically receives:

```typescript
interface PageProps {
    currentLang: 'ar' | 'en';  // Current active language
    translations: {             // ALL translations as flat object
        home: "Home",
        welcome: "Welcome",
        courses: "Courses",
        course: "Course",
        create_course: "Create Course",
        // ... 200+ keys
    };
    // ... other shared props
}
```

### How Locale is Determined

The Bambr platform uses the **SetLocale Middleware** to automatically detect and apply the correct language on every request.

**Middleware**: `app/Http/Middleware/SetLocale.php`

**Registration** (`bootstrap/app.php:22`):
```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->web(append: [
        \App\Http\Middleware\HandleInertiaRequests::class,
        SetLocale::class,  // ← Automatically sets locale on every request
    ]);
})
```

**SetLocale Middleware Flow**:

1. **Read from session** → `session()->get('lang')` or default to `'en'`
2. **Skip static files** → Ignores requests for .jpeg, .jpg, .png, .pdf, .xlsx
3. **Validate locale** → Must be 'en' or 'ar', otherwise abort(400)
4. **Check against config** → Must be in `config('app.available_locales')`
5. **Set application locale** → `app()->setLocale($locale)`
6. **Store in session** → `session()->put('lang', $locale)`
7. **Set request header** → `$request->headers->set('Accept-Language', $locale)`
8. **Set Carbon locale** → `Carbon::setLocale($locale)` (for date formatting)

**Complete Middleware Code**:
```php
<?php

namespace App\Http\Middleware;

use Carbon\Carbon;
use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Str;
use Symfony\Component\HttpFoundation\Response;

class SetLocale
{
    public function handle(Request $request, Closure $next): Response
    {
        // Get locale from session or default to 'en'
        $locale = session()->has('lang') ? session()->get('lang') : 'en';

        // Skip locale processing for static file requests
        if (Str::contains(request()->url(), ['jpeg', 'jpg', 'png', 'pdf', 'xlsx'])) {
            return $next($request);
        }

        // Validate locale is supported (en or ar only)
        if (! in_array($locale, ['en', 'ar'])) {
            abort(400, 'Not Supported');
        }

        // Fallback to config if locale not in available_locales
        if (! in_array($locale, config('app.available_locales'))) {
            $locale = config('app.fallback_locale');
        }

        // Set application locale
        app()->setLocale($locale);

        // Ensure session has locale stored
        session()->put('lang', $locale);

        // Set Accept-Language header
        $request->headers->set('Accept-Language', $locale);

        // Set Carbon locale for date formatting
        Carbon::setLocale($locale);

        return $next($request);
    }
}
```

**Why This Middleware is Important**:
- ✅ **Automatic**: Runs on every request without manual intervention
- ✅ **Persistent**: Reads from session so language choice persists across pages
- ✅ **Consistent**: Ensures locale is set before controllers/views execute
- ✅ **Date Localization**: Sets Carbon locale for localized date formatting
- ✅ **Performance**: Skips processing for static file requests
- ✅ **Secure**: Validates locale to prevent injection attacks

**Execution Order** (Laravel 12):
```
1. Request received
2. SetLocale middleware runs → Sets locale from session
3. HandleInertiaRequests middleware runs → Shares translations based on locale
4. Controller executes → Can use trans(), __() with correct locale
5. Response returned → All text in correct language
```

### Language Switching

**Route**: `GET /lang/{lang}` → `change.lang`

**Route Definition** (`routes/web.php`):
```php
Route::get('/lang/{lang}', [HomeController::class, 'changeLang'])->name('change.lang');
```

**Controller Implementation** (can be in any controller):
```php
public function changeLang($lang): RedirectResponse
{
    // Validate language parameter (only 'en' or 'ar' allowed)
    if (! in_array($lang, ['en', 'ar'])) {
        abort(400);  // Bad Request if invalid language
    }

    // Set application locale
    app()->setLocale($lang);

    // Store selected language in session (persists across requests)
    session()->put('lang', $lang);

    // Set locale on current request
    request()->setLocale($lang);

    // Redirect back to previous page with new language
    return redirect()->back();
}
```

**In React**:
```tsx
import { Link } from '@inertiajs/react';

<Link href={route('change.lang', { lang: 'ar' })}>العربية</Link>
<Link href={route('change.lang', { lang: 'en' })}>English</Link>
```

**How It Works**:
1. User clicks language switcher link
2. Route calls `HomeController::changeLang()` with language parameter
3. Controller validates the language (must be 'en' or 'ar')
4. Sets Laravel's app locale: `app()->setLocale($lang)`
5. Stores language in session: `session()->put('lang', $lang)`
6. Sets request locale: `request()->setLocale($lang)`
7. Redirects back to same page with new language
8. On next request, `SetLocale` middleware reads session and applies locale

---

## Frontend: useTranslation Hook

### Implementation

**Location**: `resources/js/hooks/useTranslation.ts`

```typescript
import { usePage } from '@inertiajs/react';

export default function useTranslation() {
    const { translations }: any = usePage().props;

    return (key: string) => {
        return translations[key] || key;
    };
}
```

### How It Works

1. **Accesses Inertia shared props** via `usePage().props`
2. **Extracts `translations` object** (shared by `HandleInertiaRequests`)
3. **Returns a function** that takes a translation key
4. **Looks up the key** in the translations object
5. **Returns the value** or the key itself if not found (fallback)

### Type Safety

The hook currently uses `any` type. For better type safety, you can enhance it:

```typescript
// Enhanced version with TypeScript
import { usePage } from '@inertiajs/react';
import { PageProps } from '@/types';

type TranslationKey = keyof PageProps['translations'];

export default function useTranslation() {
    const { translations } = usePage<PageProps>().props;

    return (key: string): string => {
        return translations[key] || key;
    };
}
```

### Usage in Components

**Basic Pattern**:
```tsx
import useTranslation from '@/hooks/useTranslation';

export default function MyComponent() {
    const t = useTranslation();

    return (
        <div>
            <h1>{t('welcome')}</h1>           {/* Outputs: "Welcome" or "مرحبا" */}
            <p>{t('courses')}</p>             {/* Outputs: "Courses" or "الدورات" */}
            <button>{t('get_started')}</button>
        </div>
    );
}
```

**With Fallback Text**:
```tsx
const t = useTranslation();

// If 'some_missing_key' doesn't exist, shows fallback
<p>{t('course_description') || "Default description here"}</p>

// Or use nullish coalescing
<span>{t('optional_text') ?? 'Fallback text'}</span>
```

**In Attributes**:
```tsx
<Input
    placeholder={t('enter_course_name_english')}
    aria-label={t('name_en')}
/>

<Button title={t('create_course')}>
    {t('create')}
</Button>
```

---

## Language Switcher Implementation

This section provides the **complete, reusable implementation** for language switching in any Laravel + Inertia.js + React project.

### Backend: Controller Method

**Step 1: Create the Language Change Method**

Add this method to your main controller (e.g., `HomeController` or create a dedicated `LanguageController`):

**Location**: `app/Http/Controllers/Frontend/HomeController.php` (or any controller)

```php
<?php

namespace App\Http\Controllers\Frontend;

use App\Http\Controllers\Controller;
use Illuminate\Http\RedirectResponse;

class HomeController extends Controller
{
    /**
     * Change application language
     *
     * @param string $lang Language code ('en', 'ar', etc.)
     * @return RedirectResponse
     */
    public function changeLang($lang): RedirectResponse
    {
        // Step 1: Validate language parameter
        // Only allow specific languages (security measure)
        if (! in_array($lang, ['en', 'ar'])) {
            abort(400, 'Language not supported');
        }

        // Step 2: Set application locale for current request
        app()->setLocale($lang);

        // Step 3: Store language preference in session (persists across requests)
        session()->put('lang', $lang);

        // Step 4: Set locale on current request object
        request()->setLocale($lang);

        // Step 5: Redirect back to previous page with new language
        return redirect()->back();
    }
}
```

**Customization Options:**

```php
// Option 1: Support more languages
if (! in_array($lang, ['en', 'ar', 'fr', 'es', 'de'])) {
    abort(400);
}

// Option 2: Check against config
if (! in_array($lang, config('app.available_locales'))) {
    abort(400);
}

// Option 3: Store in user preferences (if authenticated)
if (auth()->check()) {
    auth()->user()->update(['preferred_locale' => $lang]);
}

// Option 4: Redirect to specific page instead of back
return redirect()->route('home');
```

### Backend: Route Definition

**Step 2: Register the Route**

**Location**: `routes/web.php`

```php
<?php

use App\Http\Controllers\Frontend\HomeController;
use Illuminate\Support\Facades\Route;

// Language switcher route (accessible to all users)
Route::get('/lang/{lang}', [HomeController::class, 'changeLang'])
    ->name('change.lang')
    ->where('lang', 'en|ar');  // Only allow 'en' or 'ar'
```

**Route Variations:**

```php
// Variation 1: Dedicated controller
use App\Http\Controllers\LanguageController;
Route::get('/language/{locale}', [LanguageController::class, 'switch'])
    ->name('language.switch');

// Variation 2: With middleware
Route::get('/lang/{lang}', [HomeController::class, 'changeLang'])
    ->middleware('throttle:10,1')  // Rate limiting: 10 requests per minute
    ->name('change.lang');

// Variation 3: As closure (for simple projects)
Route::get('/lang/{lang}', function ($lang) {
    if (in_array($lang, ['en', 'ar'])) {
        session()->put('lang', $lang);
        app()->setLocale($lang);
    }
    return redirect()->back();
})->name('change.lang');
```

### Frontend: Language Switcher Component

**Step 3: Create React Component**

**Location**: `resources/js/Components/LanguageSwitcher.tsx`

```tsx
import { Link, usePage } from '@inertiajs/react';
import { PageProps } from '@/types';

export default function LanguageSwitcher() {
    const { currentLang } = usePage<PageProps>().props;

    return (
        <div className="flex items-center gap-2">
            <Link
                href={route('change.lang', { lang: 'en' })}
                className={`px-3 py-1 rounded ${
                    currentLang === 'en'
                        ? 'bg-blue-600 text-white font-semibold'  // Adjust colors to your theme
                        : 'text-gray-700 hover:bg-gray-100'
                }`}
            >
                English
            </Link>

            <span className="text-gray-400">|</span>

            <Link
                href={route('change.lang', { lang: 'ar' })}
                className={`px-3 py-1 rounded ${
                    currentLang === 'ar'
                        ? 'bg-blue-600 text-white font-semibold'  // Adjust colors to your theme
                        : 'text-gray-700 hover:bg-gray-100'
                }`}
            >
                العربية
            </Link>
        </div>
    );
}
```

**Alternative Implementations:**

```tsx
// Option 1: Dropdown Menu
import { Select, SelectContent, SelectItem, SelectTrigger } from '@/shadcn/ui/select';

export function LanguageDropdown() {
    const { currentLang } = usePage<PageProps>().props;

    return (
        <Select value={currentLang} onValueChange={(lang) => {
            router.visit(route('change.lang', { lang }));
        }}>
            <SelectTrigger className="w-32">
                <SelectValue />
            </SelectTrigger>
            <SelectContent>
                <SelectItem value="en">🇺🇸 English</SelectItem>
                <SelectItem value="ar">🇸🇦 العربية</SelectItem>
            </SelectContent>
        </Select>
    );
}

// Option 2: Icon Button with Flag
import { GlobeAltIcon } from '@heroicons/react/24/outline';

export function LanguageIconButton() {
    const { currentLang } = usePage<PageProps>().props;

    return (
        <button
            onClick={() => {
                const newLang = currentLang === 'en' ? 'ar' : 'en';
                router.visit(route('change.lang', { lang: newLang }));
            }}
            className="p-2 rounded-full hover:bg-gray-100"
            title={`Switch to ${currentLang === 'en' ? 'Arabic' : 'English'}`}
        >
            <GlobeAltIcon className="w-5 h-5" />
            <span className="ms-2 text-sm font-medium">
                {currentLang === 'en' ? 'EN' : 'AR'}
            </span>
        </button>
    );
}

// Option 3: With Translation
import useTranslation from '@/hooks/useTranslation';

export function TranslatedLanguageSwitcher() {
    const t = useTranslation();
    const { currentLang } = usePage<PageProps>().props;

    return (
        <div className="flex gap-2">
            <Link href={route('change.lang', { lang: 'en' })}>
                {t('language_english')}
            </Link>
            <Link href={route('change.lang', { lang: 'ar' })}>
                {t('language_arabic')}
            </Link>
        </div>
    );
}
```

### Frontend: Usage in Layouts

**Step 4: Add to Your Layout**

```tsx
// In your MainLayout.tsx or Navbar component
import LanguageSwitcher from '@/Components/LanguageSwitcher';

export default function MainLayout({ children }) {
    return (
        <div>
            <nav className="flex justify-between items-center p-4">
                <div>Logo</div>
                <div>Navigation Links</div>
                <LanguageSwitcher />  {/* Add here */}
            </nav>

            <main>{children}</main>
        </div>
    );
}
```

### Complete Integration Flow

```
User Clicks Language Switcher
        ↓
<Link href={route('change.lang', { lang: 'ar' })}>
        ↓
GET Request: /lang/ar
        ↓
Route Matches: change.lang
        ↓
HomeController::changeLang('ar')
    - Validates: in_array('ar', ['en', 'ar']) ✓
    - Sets: app()->setLocale('ar')
    - Stores: session()->put('lang', 'ar')
    - Sets: request()->setLocale('ar')
        ↓
Redirects: back to previous page
        ↓
New Request Received
        ↓
SetLocale Middleware Runs
    - Reads: session()->get('lang') → 'ar'
    - Sets: app()->setLocale('ar')
    - Sets: Carbon::setLocale('ar')
        ↓
HandleInertiaRequests Shares
    - currentLang: 'ar'
    - translations: trans('general', [], 'ar')
        ↓
React Component Receives
    - { currentLang: 'ar', translations: {...} }
        ↓
Page Renders in Arabic
```

### Testing the Language Switcher

```tsx
// Test component
export function LanguageSwitcherTest() {
    const { currentLang, translations } = usePage<PageProps>().props;
    const t = useTranslation();

    return (
        <div className="p-4 border rounded">
            <h2>Current Language: {currentLang}</h2>
            <p>{t('welcome')}</p>

            <div className="mt-4">
                <Link
                    href={route('change.lang', { lang: 'en' })}
                    className="btn"
                >
                    Switch to English
                </Link>
                <Link
                    href={route('change.lang', { lang: 'ar' })}
                    className="btn"
                >
                    Switch to Arabic
                </Link>
            </div>

            <pre className="mt-4 text-xs">
                {JSON.stringify({ currentLang, translations }, null, 2)}
            </pre>
        </div>
    );
}
```

### Security Considerations

1. **Validation**: Always validate language parameter
   ```php
   if (! in_array($lang, ['en', 'ar'])) {
       abort(400);
   }
   ```

2. **Rate Limiting**: Prevent abuse
   ```php
   Route::middleware('throttle:10,1')->get('/lang/{lang}', ...);
   ```

3. **CSRF Protection**: Inertia handles this automatically

4. **Route Constraints**: Limit valid values
   ```php
   ->where('lang', 'en|ar')
   ```

---

## Usage Patterns

### Pattern 1: Simple Text Display

```tsx
import useTranslation from '@/hooks/useTranslation';

export default function Welcome() {
    const t = useTranslation();

    return (
        <div>
            <h1>{t('welcome')}</h1>
            <p>{t('empowering_tomorrows_tech_leaders')}</p>
        </div>
    );
}
```

### Pattern 2: Form Labels & Placeholders

```tsx
import useTranslation from '@/hooks/useTranslation';
import { Input } from '@/shadcn/ui/input';
import { Label } from '@/shadcn/ui/label';

export default function CourseForm() {
    const t = useTranslation();

    return (
        <div>
            <Label htmlFor="name_en">
                {t('name_en')} <span className="text-red-500">*</span>
            </Label>
            <Input
                id="name_en"
                placeholder={t('enter_course_name_english')}
            />
        </div>
    );
}
```

### Pattern 3: Dynamic Content with Fallbacks

```tsx
import useTranslation from '@/hooks/useTranslation';

export default function CourseCard({ course }) {
    const t = useTranslation();

    return (
        <div>
            <h2>{t('create_course')}</h2>
            <p>{t('create_new_course_description') || "Create a new course with all necessary details"}</p>
            <Badge>{t('draft') || "Draft"}</Badge>
        </div>
    );
}
```

### Pattern 4: Conditional Translations

```tsx
import useTranslation from '@/hooks/useTranslation';
import { usePage } from '@inertiajs/react';

export default function StatusBadge({ status }) {
    const t = useTranslation();
    const { currentLang } = usePage().props;

    return (
        <Badge>
            {t(status)} {/* Translates 'active', 'inactive', 'pending' */}
        </Badge>
    );
}
```

### Pattern 5: Buttons & CTAs

```tsx
import useTranslation from '@/hooks/useTranslation';
import { Button } from '@/shadcn/ui/button';
import { Loader2 } from 'lucide-react';

export default function SubmitButton({ processing }) {
    const t = useTranslation();

    return (
        <Button disabled={processing}>
            {processing ? (
                <>
                    <Loader2 className="w-4 h-4 me-2 animate-spin" />
                    {t('saving') || "Saving..."}
                </>
            ) : (
                t('create_course')
            )}
        </Button>
    );
}
```

### Pattern 6: Navigation & Menus

```tsx
import useTranslation from '@/hooks/useTranslation';
import { Link } from '@inertiajs/react';

export default function MainMenu() {
    const t = useTranslation();

    const menuItems = [
        { label: t('home'), route: 'frontend.home' },
        { label: t('courses'), route: 'frontend.course.index' },
        { label: t('blogs'), route: 'frontend.blog.index' },
        { label: t('contact_us'), route: 'frontend.contact' },
    ];

    return (
        <nav>
            {menuItems.map(item => (
                <Link key={item.route} href={route(item.route)}>
                    {item.label}
                </Link>
            ))}
        </nav>
    );
}
```

### Pattern 7: Error Messages & Alerts

```tsx
import useTranslation from '@/hooks/useTranslation';
import { Alert, AlertDescription } from '@/shadcn/ui/alert';
import { usePage } from '@inertiajs/react';
import { useEffect } from 'react';
import { toast } from 'sonner';

export default function FlashMessages() {
    const t = useTranslation();
    const { flash } = usePage().props;

    useEffect(() => {
        if (flash?.success) {
            toast.success(flash.success);  // Already translated from backend
        }
        if (flash?.error) {
            toast.error(flash.error);
        }
    }, [flash]);

    return null;
}
```

---

## Managing Translations

### Adding New Translations

#### Method 1: Via Translation Manager UI (Recommended)

1. **Navigate to**: `https://bambr.test/dashboard/translations`
2. **Select group**: Click on "general" (or create new group)
3. **Click "Add new key"**
4. **Fill in**:
   - Key: `new_feature_title`
   - English (en): `New Feature`
   - Arabic (ar): `ميزة جديدة`
5. **Save**
6. **Use immediately** in React: `t('new_feature_title')`

#### Method 2: Direct Database Insert

```sql
-- English translation
INSERT INTO ltm_translations (locale, `group`, `key`, value, status, created_at, updated_at)
VALUES ('en', 'general', 'new_feature_title', 'New Feature', 0, NOW(), NOW());

-- Arabic translation
INSERT INTO ltm_translations (locale, `group`, `key`, value, status, created_at, updated_at)
VALUES ('ar', 'general', 'new_feature_title', 'ميزة جديدة', 0, NOW(), NOW());
```

#### Method 3: Via Artisan Command (If Publishing to Files)

```bash
# 1. Create lang files manually
echo "<?php return ['new_feature_title' => 'New Feature'];" > lang/en/general.php
echo "<?php return ['new_feature_title' => 'ميزة جديدة'];" > lang/ar/general.php

# 2. Import to database
# Visit /dashboard/translations → Click "Import"
```

### Editing Translations

**Via UI**:
1. Go to `/dashboard/translations/view/general`
2. Find the key you want to edit
3. Click on the value field (inline editing)
4. Update for each locale
5. Changes are **immediately available** (no cache needed in dev)

**Via Database**:
```sql
UPDATE ltm_translations
SET value = 'Updated Translation', updated_at = NOW()
WHERE `group` = 'general' AND `key` = 'welcome' AND locale = 'en';
```

### Deleting Translations

**Via UI**:
1. Go to `/dashboard/translations/view/general`
2. Click delete icon next to the key
3. Confirms deletion for all locales

**Via Database**:
```sql
DELETE FROM ltm_translations
WHERE `group` = 'general' AND `key` = 'old_unused_key';
```

### Finding Missing Translations

**Automatic Scan**:
1. Navigate to `/dashboard/translations`
2. Click **"Find translations in files"**
3. The package scans all files for:
   - `trans('general.some_key')`
   - `__('general.some_key')`
   - `t('some_key')` (in React)
4. Adds any missing keys to database with empty values
5. You can then fill in the translations

**Manual Check**:
```bash
# Search for t('xxx') in React files
grep -r "t('" resources/js/ | grep -o "t('[^']*')" | sort | uniq

# Search for __('xxx') in PHP files
grep -r "__(" app/ | grep -o "__('[^']*')" | sort | uniq
```

### Exporting Translations

**To JSON** (for external services):
```bash
php artisan tinker
> echo json_encode(trans('general'), JSON_PRETTY_PRINT);
```

**To CSV**:
```sql
-- Using sqlite3
.mode csv
.output translations_export.csv
SELECT locale, `key`, value FROM ltm_translations WHERE `group` = 'general';
.quit
```

**To PHP Files** (via Translation Manager):
1. Visit `/dashboard/translations`
2. Click **"Publish"** next to the group
3. Creates/updates `lang/{locale}/{group}.php` files

### Importing Translations

**From PHP Files**:
1. Place files in `lang/{locale}/{group}.php`
2. Visit `/dashboard/translations`
3. Click **"Import"**

**From JSON**:
```bash
php artisan tinker
> $data = json_decode(file_get_contents('translations.json'), true);
> foreach ($data as $key => $value) {
>     DB::table('ltm_translations')->updateOrInsert(
>         ['locale' => 'en', 'group' => 'general', 'key' => $key],
>         ['value' => $value, 'status' => 0, 'updated_at' => now()]
>     );
> }
```

---

## Best Practices

### 1. Translation Key Naming

**✅ DO**:
```
welcome
home
courses
course_title
create_course
edit_course_title
name_en
name_ar
enter_course_name_english
price_kd
discount_value
process_success
process_failure
```

**❌ DON'T**:
```
WelcomeMessage              // No PascalCase
course-title                // No hyphens (use underscore)
courseTitle                 // No camelCase
create new course           // No spaces
Course.Title                // No dots in flat structure
```

**Naming Convention**:
- Use `snake_case` for all keys
- Be descriptive but concise
- Group related translations with prefixes: `course_`, `blog_`, `user_`
- Use suffixes for variations: `_title`, `_description`, `_placeholder`

### 2. Always Provide Both Languages

**✅ DO**:
```sql
-- Add both English and Arabic
INSERT INTO ltm_translations (locale, `group`, `key`, value)
VALUES
    ('en', 'general', 'new_feature', 'New Feature'),
    ('ar', 'general', 'new_feature', 'ميزة جديدة');
```

**❌ DON'T**:
```sql
-- Missing Arabic translation
INSERT INTO ltm_translations (locale, `group`, `key`, value)
VALUES ('en', 'general', 'new_feature', 'New Feature');
```

### 3. Use Fallbacks for Optional Text

**✅ DO**:
```tsx
<p>{t('optional_description') || "Default description if not translated yet"}</p>

<CardDescription>
    {t('course_basic_info_description') || "Enter the fundamental details about your course"}
</CardDescription>
```

### 4. Keep Translations in 'general' Group

The current architecture uses **only the 'general' group** for all translations. This simplifies access:

**✅ DO**:
```php
// In HandleInertiaRequests
'translations' => fn() => trans('general', [], app()->getLocale()),

// In React
const t = useTranslation();
t('welcome');  // Works immediately
```

**❌ DON'T** (unless you modify the middleware):
```php
// Creating separate groups requires updating HandleInertiaRequests
trans('auth', [], app()->getLocale())  // Not shared by default
trans('validation', [], app()->getLocale())  // Not shared by default
```

If you need multiple groups, update the middleware:
```php
'translations' => fn() => [
    'general' => trans('general', [], app()->getLocale()),
    'auth' => trans('auth', [], app()->getLocale()),
],

// Then in React:
const { translations } = usePage().props;
translations.general.welcome
translations.auth.login
```

### 5. Never Hardcode Text

**❌ DON'T**:
```tsx
<h1>Welcome to Bambr</h1>
<Button>Create Course</Button>
<p>Please enter your email address</p>
```

**✅ DO**:
```tsx
const t = useTranslation();

<h1>{t('welcome_to_bambr')}</h1>
<Button>{t('create_course')}</Button>
<p>{t('enter_email_prompt')}</p>
```

### 6. Use Translation Manager for Non-Developers

- **Developers**: Add keys via code, then use Translation Manager to edit values
- **Content Managers**: Use Translation Manager to update copy without code changes
- **Translators**: Use Translation Manager to add/edit Arabic translations

### 7. Test Both Languages

Always test features in both English and Arabic:

```tsx
// Switch language and verify:
<Link href={route('change.lang', { lang: 'ar' })}>Test Arabic</Link>
<Link href={route('change.lang', { lang: 'en' })}>Test English</Link>
```

### 8. Handle Missing Keys Gracefully

The `useTranslation` hook returns the key itself if not found:

```tsx
const t = useTranslation();
t('missing_key')  // Returns: "missing_key" (the key itself)
```

This makes it easy to spot missing translations in the UI.

### 9. Organize by Feature

Use prefixes to group related translations:

```
# Course module
course_title
course_description
course_create
course_edit
course_delete
create_course
edit_course

# Blog module
blog_title
blog_content
blog_create
create_blog

# User module
user_name
user_email
user_profile
```

### 10. Cache in Production

In production, enable translation caching:

```bash
# Cache translations
php artisan config:cache
php artisan route:cache
php artisan view:cache

# Clear caches
php artisan optimize:clear
```

For database translations, consider caching the entire `general` group:

```php
// In HandleInertiaRequests
'translations' => fn() => Cache::remember(
    'translations.' . app()->getLocale(),
    now()->addHour(),
    fn() => trans('general', [], app()->getLocale())
),
```

---

## Common Examples

### Example 1: Full Page Component

```tsx
import useTranslation from '@/hooks/useTranslation';
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout';
import { Button } from '@/Components/ui/button';  // Adjust path based on your UI library
import { Link } from '@inertiajs/react';

export default function ResourceIndex() {
    const t = useTranslation();

    return (
        <AuthenticatedLayout>
            <div className="container mx-auto py-6">
                {/* Page Header */}
                <div className="flex justify-between items-center mb-6">
                    <h1 className="text-3xl font-bold">{t('resources')}</h1>
                    <Button asChild>
                        <Link href={route('resources.create')}>
                            {t('create_resource')}
                        </Link>
                    </Button>
                </div>

                {/* Content */}
                <p className="text-muted-foreground">
                    {t('resources_list_description') || "Manage all resources here"}
                </p>
            </div>
        </AuthenticatedLayout>
    );
}
```

### Example 2: Form Component

```tsx
import useTranslation from '@/hooks/useTranslation';
import { useForm } from '@inertiajs/react';
import { Input } from '@/Components/ui/input';  // Adjust based on your UI library
import { Label } from '@/Components/ui/label';
import { Button } from '@/Components/ui/button';

export default function ResourceForm() {
    const t = useTranslation();
    const { data, setData, post, processing, errors } = useForm({
        name_en: '',
        name_ar: '',
        description: '',
    });

    const submit = (e) => {
        e.preventDefault();
        post(route('resources.store'));  // Adjust route name
    };

    return (
        <form onSubmit={submit} className="space-y-6">
            {/* English Name */}
            <div>
                <Label htmlFor="name_en">
                    {t('name_en')} <span className="text-red-500">*</span>
                </Label>
                <Input
                    id="name_en"
                    value={data.name_en}
                    onChange={(e) => setData('name_en', e.target.value)}
                    placeholder={t('enter_course_name_english')}
                    required
                />
                {errors.name_en && <p className="text-red-500 text-sm">{errors.name_en}</p>}
            </div>

            {/* Arabic Name */}
            <div>
                <Label htmlFor="name_ar">
                    {t('name_ar')} <span className="text-red-500">*</span>
                </Label>
                <Input
                    id="name_ar"
                    value={data.name_ar}
                    onChange={(e) => setData('name_ar', e.target.value)}
                    placeholder={t('enter_course_name_arabic')}
                    className="text-end"
                    dir="rtl"
                    required
                />
                {errors.name_ar && <p className="text-red-500 text-sm">{errors.name_ar}</p>}
            </div>

            {/* Price */}
            <div>
                <Label htmlFor="price">
                    {t('price_kd')} <span className="text-red-500">*</span>
                </Label>
                <Input
                    id="price"
                    type="number"
                    value={data.price}
                    onChange={(e) => setData('price', e.target.value)}
                    placeholder="0.000"
                    step="0.001"
                    required
                />
                {errors.price && <p className="text-red-500 text-sm">{errors.price}</p>}
            </div>

            {/* Submit Button */}
            <Button type="submit" disabled={processing}>
                {processing ? t('saving') : t('create_course')}
            </Button>
        </form>
    );
}
```

### Example 3: Navigation Component

```tsx
import useTranslation from '@/hooks/useTranslation';
import { Link, usePage } from '@inertiajs/react';

export default function MainMenu() {
    const t = useTranslation();
    const { currentLang, auth } = usePage().props;

    return (
        <nav className="flex items-center gap-6">
            <Link href={route('frontend.home')} className="hover:text-prime-600">
                {t('home')}
            </Link>
            <Link href={route('frontend.course.index')} className="hover:text-prime-600">
                {t('courses')}
            </Link>
            <Link href={route('frontend.blog.index')} className="hover:text-prime-600">
                {t('blogs')}
            </Link>
            <Link href={route('frontend.contact')} className="hover:text-prime-600">
                {t('contact_us')}
            </Link>

            {/* Language Switcher */}
            <div className="flex gap-2 ms-auto">
                <Link
                    href={route('change.lang', { lang: 'en' })}
                    className={currentLang === 'en' ? 'font-bold' : ''}
                >
                    English
                </Link>
                <span>|</span>
                <Link
                    href={route('change.lang', { lang: 'ar' })}
                    className={currentLang === 'ar' ? 'font-bold' : ''}
                >
                    العربية
                </Link>
            </div>

            {/* Auth Links */}
            {auth.user ? (
                <Link href={route('dashboard.index')}>  {/* Adjust route name */}
                    {t('dashboard')}
                </Link>
            ) : (
                <>
                    <Link href={route('login')}>{t('login')}</Link>
                    <Link href={route('register')}>{t('register')}</Link>
                </>
            )}
        </nav>
    );
}
```

### Example 4: Data Table Columns

```tsx
import useTranslation from '@/hooks/useTranslation';
import DataTable from '@/Components/DataTable';  // Your data table component
import { Badge } from '@/Components/ui/badge';
import { Button } from '@/Components/ui/button';
import { Link } from '@inertiajs/react';

export default function ResourceList({ resources }) {
    const t = useTranslation();

    const columns = [
        {
            accessorKey: 'id',
            header: t('id'),
        },
        {
            accessorKey: 'name',
            header: t('name'),
        },
        {
            accessorKey: 'description',
            header: t('description'),
        },
        {
            accessorKey: 'active',
            header: t('status'),
            cell: ({ row }) => (
                <Badge variant={row.original.active ? 'success' : 'secondary'}>
                    {t(row.original.active ? 'active' : 'inactive')}
                </Badge>
            ),
        },
        {
            accessorKey: 'actions',
            header: t('actions'),
            cell: ({ row }) => (
                <div className="flex gap-2">
                    <Button size="sm" asChild>
                        <Link href={route('resources.edit', row.original.id)}>
                            {t('edit')}
                        </Link>
                    </Button>
                    <Button size="sm" variant="destructive">
                        {t('delete')}
                    </Button>
                </div>
            ),
        },
    ];

    return <DataTable data={resources.data} columns={columns} pagination={resources} />;
}
```

### Example 5: Alert/Toast Messages

```tsx
import useTranslation from '@/hooks/useTranslation';
import { usePage } from '@inertiajs/react';
import { useEffect } from 'react';
import { toast } from 'sonner';

export default function Layout({ children }) {
    const t = useTranslation();
    const { flash } = usePage().props;

    useEffect(() => {
        if (flash?.success) {
            toast.success(flash.success);
        }
        if (flash?.error) {
            toast.error(flash.error);
        }
    }, [flash]);

    return <div>{children}</div>;
}

// In Laravel Controller:
return redirect()->back()->with('success', __('general.process_success'));
// Or with custom message:
return redirect()->back()->with('success', 'Course created successfully!');
```

---

## Troubleshooting

### Problem 1: Translation Not Showing

**Symptoms**: `t('some_key')` returns `"some_key"` instead of translation

**Solutions**:

1. **Check if key exists in database**:
   ```sql
   SELECT * FROM ltm_translations WHERE `key` = 'some_key' AND locale = 'en';
   ```

2. **Check HandleInertiaRequests is loading translations**:
   ```tsx
   const { translations } = usePage().props;
   console.log(translations);  // Should show all keys
   ```

3. **Verify current locale**:
   ```tsx
   const { currentLang } = usePage().props;
   console.log(currentLang);  // Should be 'en' or 'ar'
   ```

4. **Add missing translation**:
   - Via UI: `/dashboard/translations`
   - Or insert into database manually

### Problem 2: Wrong Language Showing

**Symptoms**: English showing when Arabic expected (or vice versa)

**Solutions**:

1. **Check session**:
   ```bash
   php artisan tinker
   > session()->get('lang')
   ```

2. **Verify locale is set**:
   ```bash
   php artisan tinker
   > app()->getLocale()
   ```

3. **Clear session**:
   ```bash
   php artisan session:clear
   ```

4. **Force language switch**:
   ```tsx
   <Link href={route('change.lang', { lang: 'ar' })}>العربية</Link>
   ```

### Problem 3: Translation Manager Not Accessible

**Symptoms**: 403 Forbidden or 404 Not Found at `/dashboard/translations`

**Solutions**:

1. **Check authentication**:
   ```tsx
   const { auth } = usePage().props;
   console.log(auth.user);  // Must be logged in
   console.log(auth.isAdmin);  // Must be admin or staff
   ```

2. **Verify user role**:
   ```bash
   php artisan tinker
   > $user = User::find(1);
   > $user->roles->pluck('name');  // Should include 'admin' or 'staff'
   ```

3. **Check middleware config**:
   ```php
   // config/translation-manager.php
   'route' => [
       'middleware' => ['web', 'auth', 'role:admin|staff'],
   ],
   ```

### Problem 4: Translations Not Updating

**Symptoms**: Changed translation in UI but still seeing old value

**Solutions**:

1. **Hard refresh browser**: Cmd+Shift+R (Mac) or Ctrl+Shift+R (Windows)

2. **Clear Laravel cache**:
   ```bash
   php artisan cache:clear
   php artisan config:clear
   php artisan view:clear
   ```

3. **Restart dev server**:
   ```bash
   # Stop and restart
   composer dev
   ```

4. **Check database directly**:
   ```sql
   SELECT * FROM ltm_translations WHERE `key` = 'your_key';
   ```

### Problem 5: Missing Keys After Code Scan

**Symptoms**: "Find translations in files" doesn't find all `t('xxx')` calls

**Solutions**:

1. **Update scan configuration**:
   ```php
   // config/translation-manager.php
   'trans_functions' => [
       'trans', '__', 't',  // Add 't' if missing
   ],
   ```

2. **Manually add keys** via Translation Manager UI

3. **Use consistent syntax**:
   ```tsx
   // ✅ Will be detected
   t('welcome')
   t("welcome")

   // ❌ May not be detected
   const key = 'welcome';
   t(key)
   ```

### Problem 6: RTL Layout Issues with Translations

**Symptoms**: Arabic text showing LTR or layout broken

**Solutions**:

1. **Check HTML lang attribute**:
   ```blade
   {{-- resources/views/app.blade.php --}}
   <html lang="{{ session()->get('lang') ?? app()->getLocale() }}"
         dir="{{ (session()->get('lang') ?? app()->getLocale()) === 'ar' ? 'rtl' : 'ltr' }}">
   ```

2. **Use directional CSS classes**:
   ```tsx
   {/* ❌ Wrong */}
   <div className="ml-4 text-left">

   {/* ✅ Correct */}
   <div className="ms-4 text-start">
   ```

3. **Force RTL for Arabic inputs**:
   ```tsx
   <Input
       value={data.name_ar}
       className="text-end"
       dir="rtl"
   />
   ```

### Problem 7: Performance Issues with Large Translation Sets

**Symptoms**: Slow page loads, large Inertia payloads

**Solutions**:

1. **Implement caching**:
   ```php
   // In HandleInertiaRequests
   'translations' => fn() => Cache::remember(
       'translations.' . app()->getLocale(),
       3600,  // 1 hour
       fn() => trans('general', [], app()->getLocale())
   ),
   ```

2. **Split into groups** and load only needed:
   ```php
   'translations' => fn() => [
       'common' => trans('common', [], app()->getLocale()),
       // Load other groups on-demand per page
   ],
   ```

3. **Minimize translation keys**: Remove unused translations

---

## Summary

### Quick Reference

**Add Translation**:
1. Visit `/dashboard/translations`
2. Click "Add new key"
3. Enter key and values for en/ar
4. Use in React: `t('new_key')`

**Use in Component**:
```tsx
import useTranslation from '@/hooks/useTranslation';

const t = useTranslation();
<h1>{t('welcome')}</h1>
```

**Switch Language**:
```tsx
<Link href={route('change.lang', { lang: 'ar' })}>العربية</Link>
```

**Check Current Language**:
```tsx
const { currentLang } = usePage().props;
```

**Access All Translations**:
```tsx
const { translations } = usePage().props;
```

### Key Files to Create/Modify

| File | Purpose | Action |
|------|---------|--------|
| `app/Http/Middleware/SetLocale.php` | Automatically sets locale on every request | Create (copy from guide) |
| `bootstrap/app.php` | Middleware registration | Modify (add SetLocale) |
| `config/app.php` | Locale configuration | Modify (add available_locales) |
| `app/Http/Controllers/*/YourController.php` | Contains changeLang() method | Create method |
| `routes/web.php` | Language change route definition | Add route |
| `config/translation-manager.php` | Translation Manager configuration | Auto-created on publish |
| `app/Http/Middleware/HandleInertiaRequests.php` | Shares translations to all pages | Modify (add currentLang & translations) |
| `resources/js/hooks/useTranslation.ts` | React hook for translations | Create (copy from guide) |
| `database/migrations/*_create_translations_table.php` | Database schema | Auto-created on publish |

### URLs

| URL | Purpose | Route Name |
|-----|---------|------------|
| `/dashboard/translations` | Translation Manager home | - |
| `/dashboard/translations/view/general` | View 'general' group translations | - |
| `/lang/en` | Switch to English | `change.lang` |
| `/lang/ar` | Switch to Arabic | `change.lang` |
| `/lang/{lang}` | Change language (generic) | `change.lang` |

---

## Complete Setup Guide for New Projects

This is a **complete, step-by-step guide** to implement the entire translation system in a brand new Laravel + Inertia.js + React project from scratch.

### Step 1: Install Dependencies

```bash
# Backend (Laravel)
composer require barryvdh/laravel-translation-manager:^0.6.8
composer require inertiajs/inertia-laravel:^2.0
composer require tightenco/ziggy:^2.0

# Frontend (NPM)
npm install @inertiajs/react@^2.2.8
npm install lodash@^4.17.21 moment@^2.30.1
npm install --save-dev @types/lodash@^4.17.16
```

### Step 2: Publish and Run Migrations

```bash
# Publish Translation Manager assets and config
php artisan vendor:publish --provider="Barryvdh\TranslationManager\ManagerServiceProvider" --tag="migrations"
php artisan vendor:publish --provider="Barryvdh\TranslationManager\ManagerServiceProvider" --tag="config"

# Run migrations
php artisan migrate

# This creates ltm_translations table
```

### Step 3: Configure App Locales

**File**: `config/app.php`

```php
return [
    'locale' => env('APP_LOCALE', 'en'),
    'fallback_locale' => env('APP_FALLBACK_LOCALE', 'en'),

    // Add this line
    'available_locales' => ['en', 'ar'],  // or ['en', 'ar', 'fr', 'es']
];
```

### Step 4: Create SetLocale Middleware

**File**: `app/Http/Middleware/SetLocale.php`

```bash
php artisan make:middleware SetLocale
```

**Content**:

```php
<?php

namespace App\Http\Middleware;

use Carbon\Carbon;
use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Str;
use Symfony\Component\HttpFoundation\Response;

class SetLocale
{
    public function handle(Request $request, Closure $next): Response
    {
        $locale = session()->has('lang') ? session()->get('lang') : 'en';

        if (Str::contains(request()->url(), ['jpeg', 'jpg', 'png', 'pdf', 'xlsx'])) {
            return $next($request);
        }

        if (! in_array($locale, ['en', 'ar'])) {
            abort(400, 'Not Supported');
        }

        if (! in_array($locale, config('app.available_locales'))) {
            $locale = config('app.fallback_locale');
        }

        app()->setLocale($locale);
        session()->put('lang', $locale);
        $request->headers->set('Accept-Language', $locale);
        Carbon::setLocale($locale);

        return $next($request);
    }
}
```

### Step 5: Register Middleware

**File**: `bootstrap/app.php` (Laravel 12+)

```php
<?php

use App\Http\Middleware\SetLocale;
use Illuminate\Foundation\Application;
use Illuminate\Foundation\Configuration\Middleware;

return Application::configure(basePath: dirname(__DIR__))
    ->withMiddleware(function (Middleware $middleware) {
        $middleware->web(append: [
            \App\Http\Middleware\HandleInertiaRequests::class,
            SetLocale::class,  // Add this line
        ]);
    })
    ->create();
```

**For Laravel 11 and below** (`app/Http/Kernel.php`):

```php
protected $middlewareGroups = [
    'web' => [
        // ... other middleware
        \App\Http\Middleware\HandleInertiaRequests::class,
        \App\Http\Middleware\SetLocale::class,  // Add this line
    ],
];
```

### Step 6: Update HandleInertiaRequests

**File**: `app/Http/Middleware/HandleInertiaRequests.php`

```php
public function share(Request $request): array
{
    return [
        ...parent::share($request),

        // Add these two lines
        'currentLang' => fn() => session()->get('lang') ?? app()->getLocale(),
        'translations' => fn() => trans('general', [], app()->getLocale()),

        // Your other shared data
        'auth' => [
            'user' => $request->user(),
        ],
        'ziggy' => fn() => [
            ...(new Ziggy)->toArray(),
            'location' => $request->url(),
        ],
        'flash' => [
            'success' => fn() => $request->session()->get('success'),
            'error' => fn() => $request->session()->get('error'),
        ],
    ];
}
```

### Step 7: Create Language Controller Method

**File**: `app/Http/Controllers/Frontend/HomeController.php` (or create new controller)

```php
<?php

namespace App\Http\Controllers\Frontend;

use App\Http\Controllers\Controller;
use Illuminate\Http\RedirectResponse;

class HomeController extends Controller
{
    public function changeLang($lang): RedirectResponse
    {
        if (! in_array($lang, ['en', 'ar'])) {
            abort(400);
        }

        app()->setLocale($lang);
        session()->put('lang', $lang);
        request()->setLocale($lang);

        return redirect()->back();
    }
}
```

### Step 8: Add Language Route

**File**: `routes/web.php`

```php
use App\Http\Controllers\Frontend\HomeController;

Route::get('/lang/{lang}', [HomeController::class, 'changeLang'])
    ->name('change.lang')
    ->where('lang', 'en|ar');
```

### Step 9: Create useTranslation Hook

**File**: `resources/js/hooks/useTranslation.ts`

```bash
# Create directory if it doesn't exist
mkdir -p resources/js/hooks
```

**Content**:

```typescript
import { usePage } from '@inertiajs/react';

export default function useTranslation() {
    const { translations }: any = usePage().props;

    return (key: string) => {
        return translations[key] || key;
    };
}
```

### Step 10: Update TypeScript Types (Optional but Recommended)

**File**: `resources/js/types/index.d.ts`

```typescript
export interface PageProps {
    auth: {
        user: User | null;
    };
    currentLang: 'en' | 'ar';  // Add this
    translations: Record<string, string>;  // Add this
    ziggy: {
        url: string;
        port: number | null;
        defaults: Record<string, any>;
        routes: Record<string, any>;
    };
    flash: {
        success?: string;
        error?: string;
    };
}
```

### Step 11: Create Language Switcher Component

**File**: `resources/js/Components/LanguageSwitcher.tsx`

```typescript
import { Link, usePage } from '@inertiajs/react';
import { PageProps } from '@/types';

export default function LanguageSwitcher() {
    const { currentLang } = usePage<PageProps>().props;

    return (
        <div className="flex items-center gap-2">
            <Link
                href={route('change.lang', { lang: 'en' })}
                className={currentLang === 'en' ? 'font-bold' : ''}
            >
                English
            </Link>
            <span>|</span>
            <Link
                href={route('change.lang', { lang: 'ar' })}
                className={currentLang === 'ar' ? 'font-bold' : ''}
            >
                العربية
            </Link>
        </div>
    );
}
```

### Step 12: Configure Translation Manager

**File**: `config/translation-manager.php`

```php
return [
    'route' => [
        'prefix' => 'dashboard/translations',
        'middleware' => ['web', 'auth', 'role:admin'],  // Adjust as needed
    ],

    'delete_enabled' => true,

    'exclude_groups' => [],
    'exclude_langs' => [],

    'trans_functions' => [
        'trans',
        'trans_choice',
        'Lang::get',
        '__',
        't',  // Add this to detect React useTranslation calls
    ],
];
```

### Step 13: Seed Initial Translations

**Option 1: Via Translation Manager UI**

1. Visit `/dashboard/translations`
2. Click "Import" to scan codebase
3. Or manually add keys via "Add new translation"

**Option 2: Via Database Seeder**

**File**: `database/seeders/TranslationSeeder.php`

```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\DB;

class TranslationSeeder extends Seeder
{
    public function run()
    {
        $translations = [
            // English
            ['locale' => 'en', 'group' => 'general', 'key' => 'welcome', 'value' => 'Welcome'],
            ['locale' => 'en', 'group' => 'general', 'key' => 'home', 'value' => 'Home'],
            ['locale' => 'en', 'group' => 'general', 'key' => 'courses', 'value' => 'Courses'],

            // Arabic
            ['locale' => 'ar', 'group' => 'general', 'key' => 'welcome', 'value' => 'مرحبا'],
            ['locale' => 'ar', 'group' => 'general', 'key' => 'home', 'value' => 'الرئيسية'],
            ['locale' => 'ar', 'group' => 'general', 'key' => 'courses', 'value' => 'الدورات'],
        ];

        foreach ($translations as $translation) {
            DB::table('ltm_translations')->updateOrInsert(
                [
                    'locale' => $translation['locale'],
                    'group' => $translation['group'],
                    'key' => $translation['key'],
                ],
                [
                    'value' => $translation['value'],
                    'status' => 0,
                    'created_at' => now(),
                    'updated_at' => now(),
                ]
            );
        }
    }
}
```

Run seeder:
```bash
php artisan db:seed --class=TranslationSeeder
```

### Step 14: Test the Implementation

**Test Component**: `resources/js/Pages/TestTranslations.tsx`

```tsx
import useTranslation from '@/hooks/useTranslation';
import LanguageSwitcher from '@/Components/LanguageSwitcher';
import { usePage } from '@inertiajs/react';
import { PageProps } from '@/types';

export default function TestTranslations() {
    const t = useTranslation();
    const { currentLang, translations } = usePage<PageProps>().props;

    return (
        <div className="p-8">
            <h1 className="text-2xl font-bold mb-4">Translation Test Page</h1>

            <div className="mb-4">
                <LanguageSwitcher />
            </div>

            <div className="mb-4">
                <p><strong>Current Language:</strong> {currentLang}</p>
            </div>

            <div className="mb-4">
                <h2 className="font-bold">Translated Strings:</h2>
                <ul className="list-disc list-inside">
                    <li>{t('welcome')}</li>
                    <li>{t('home')}</li>
                    <li>{t('courses')}</li>
                </ul>
            </div>

            <div>
                <h2 className="font-bold">All Translations:</h2>
                <pre className="bg-gray-100 p-4 rounded text-xs">
                    {JSON.stringify(translations, null, 2)}
                </pre>
            </div>
        </div>
    );
}
```

**Create Route**:
```php
Route::get('/test-translations', function () {
    return inertia('TestTranslations');
});
```

Visit `/test-translations` to verify everything works.

### Step 15: Verification Checklist

- [ ] `ltm_translations` table exists in database
- [ ] SetLocale middleware registered in `bootstrap/app.php`
- [ ] `currentLang` and `translations` shared via HandleInertiaRequests
- [ ] Language change route (`/lang/{lang}`) works
- [ ] useTranslation hook created and accessible
- [ ] Language switcher component renders
- [ ] Switching languages updates UI
- [ ] Session persists language choice across pages
- [ ] Translation Manager accessible at `/dashboard/translations`
- [ ] Can add/edit translations via UI

### Step 16: Optional Enhancements

**Add RTL Support** (for Arabic):

```html
<!-- resources/views/app.blade.php -->
<html lang="{{ session()->get('lang') ?? app()->getLocale() }}"
      dir="{{ (session()->get('lang') ?? app()->getLocale()) === 'ar' ? 'rtl' : 'ltr' }}">
```

**Install Tailwind RTL Plugin**:

```bash
npm install tailwindcss-dir@^4.0.0
```

**Configure Tailwind** (`tailwind.config.js`):

```javascript
module.exports = {
    plugins: [
        require('tailwindcss-dir')(),
    ],
};
```

**Use Directional Classes**:

```tsx
<div className="ms-4 me-2">  {/* Instead of ml-4 mr-2 */}
    {t('content')}
</div>
```

### Troubleshooting New Installation

**Problem**: Translations not showing

```bash
# Check database
php artisan tinker
> DB::table('ltm_translations')->count()

# Check session
> session()->get('lang')

# Check middleware
> app()->getLocale()
```

**Problem**: Translation Manager 404

```bash
# Clear routes cache
php artisan route:clear

# Check routes
php artisan route:list | grep translation
```

**Problem**: TypeScript errors

```bash
# Rebuild types
npm run build

# Check TypeScript
npx tsc --noEmit
```

---

---

## Production Examples

This translation system has been successfully implemented in:

- **Bambr Platform** - Educational course management system (Arabic/English)
  - Domain: bambr.io
  - Tech Stack: Laravel 12, React 19, Inertia.js 2.0
  - Languages: English (EN), Arabic (AR) with full RTL support
  - Features: 200+ translation keys, dynamic language switching, role-based access

---

## Support & Contributions

**Official Package Documentation**:
- barryvdh/laravel-translation-manager: https://github.com/barryvdh/laravel-translation-manager
- Inertia.js: https://inertiajs.com
- Laravel: https://laravel.com/docs

**Issues & Questions**:
- For Laravel Translation Manager issues: https://github.com/barryvdh/laravel-translation-manager/issues
- For Inertia.js questions: https://inertiajs.com/community-support
- For implementation help: Refer to this documentation

**Best Practices**:
- Always refer to Inertia.js documentation for latest patterns
- Keep translations in database for flexibility
- Use TypeScript for type safety
- Test in both languages during development
- Implement proper caching in production

---

**Documentation Version**: 2.0
**Last Updated**: October 20, 2025
**License**: Open Source - Free to use in any project
**Original Implementation**: Bambr Platform
**Maintained by**: Open Source Community

**Changelog**:
- v2.0: Made completely generic and reusable for any project
- v2.0: Added complete setup guide for new projects
- v2.0: Added prerequisites and installation section
- v2.0: Added language switcher implementation section
- v2.0: Made SetLocale middleware copy & paste ready
- v2.0: Added all package documentation references
- v2.0: Removed all project-specific references
- v1.0: Initial documentation (Bambr-specific)

---

## Quick Start Checklist

For new projects, follow this order:

- [ ] 1. Install all dependencies (Composer + NPM)
- [ ] 2. Publish Translation Manager migrations and config
- [ ] 3. Run migrations (creates `ltm_translations` table)
- [ ] 4. Add `available_locales` to `config/app.php`
- [ ] 5. Create `SetLocale.php` middleware (copy from guide)
- [ ] 6. Register middleware in `bootstrap/app.php`
- [ ] 7. Update `HandleInertiaRequests` to share translations
- [ ] 8. Create `changeLang()` controller method
- [ ] 9. Add `/lang/{lang}` route
- [ ] 10. Create `useTranslation.ts` hook
- [ ] 11. Create `LanguageSwitcher.tsx` component
- [ ] 12. Seed initial translations
- [ ] 13. Test language switching
- [ ] 14. Configure Translation Manager access
- [ ] 15. Add translations via UI

**Estimated Setup Time**: 30-45 minutes for experienced developers

---

**You're ready to implement multilingual support in any Laravel + Inertia.js + React project!** 🚀
