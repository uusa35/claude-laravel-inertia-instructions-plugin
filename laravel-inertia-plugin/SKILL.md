---
name: laravel-inertia-organization
description: Comprehensive development standards for Laravel + Inertia.js (React/TypeScript) projects using Backend/Frontend separation, Tailwind CSS, shadcn/ui components, multi-language translation system, and best-practice packages (Intervention Image, Spatie Permissions, Pest). Use this skill ONLY when working with Laravel + Inertia + React/TypeScript projects for structure, styling, translations, testing, and package implementation.
---

# Laravel Inertia React Project Organization

This skill defines strict organizational conventions for Laravel applications using Inertia.js with React and TypeScript. These patterns ensure consistent Backend/Frontend separation across controllers, views, and routes.

## When to Use This Skill

Apply these conventions ONLY when:
- The project uses Laravel + Inertia.js + React + TypeScript
- Creating new controllers, pages, or routes
- Refactoring existing project structure
- Organizing module-based features

**Do NOT apply** to other Laravel projects (API-only, Blade-based, Vue-based, etc.)

## Development Tools & Standards

This skill enforces specific tools and packages for all Laravel Inertia React projects:

### Required Frontend Stack

**Tailwind CSS + shadcn/ui**: Always use Tailwind CSS for styling and shadcn/ui components for UI elements.

- Use the latest implementations from official documentation
- Prefer shadcn/ui components over custom implementations
- Access shadcn registry for additional free components when needed

**When to fetch documentation**: Before implementing any shadcn component or Tailwind utility, use web_fetch to retrieve the latest documentation if uncertain about:
- Component API or props
- Tailwind class names for complex layouts
- shadcn/ui installation or configuration
- New component patterns or best practices

### Required Backend Packages

**Image Optimization**: Use Intervention Image for all image processing.

```bash
# Install latest version
composer require intervention/image
```

Use for: uploads, resizing, optimization, thumbnails, format conversion.

**Permissions**: Use Spatie Laravel Permission for roles and permissions.

```bash
# Install latest version
composer require spatie/laravel-permission
```

Documentation: https://spatie.be/docs/laravel-permission/v6/introduction

**When to fetch documentation**: Use web_fetch to check Spatie documentation when:
- Setting up permissions for the first time
- Implementing role-based access control
- Using middleware or gates
- Unsure about API methods

### Testing Standards

**Pest PHP**: Use Pest (not PHPUnit) for all tests.

```bash
# Install latest version
composer require pestphp/pest --dev
composer require pestphp/pest-plugin-laravel --dev
```

- Write tests in Pest syntax
- Use descriptive test names
- Follow Pest best practices

**When to fetch documentation**: Use web_fetch to check Pest documentation when:
- Writing new test patterns
- Using specific assertions
- Setting up test configuration
- Implementing advanced testing features

### Translation & Localization System

**Database-Driven Translations**: Use barryvdh/laravel-translation-manager for multi-language support.

```bash
# Install translation manager
composer require barryvdh/laravel-translation-manager
```

**Features**:
- Multi-language support (English, Arabic, French, Spanish, etc.)
- RTL/LTR support for bidirectional languages
- Web-based translation management UI at `/translations`
- Shared translations between Laravel backend and React frontend
- Session-based language persistence
- TypeScript-safe `useTranslation()` hook
- Language switcher component

**Core Implementation Components**:
1. **SetLocale Middleware**: Handles language detection and session persistence
2. **HandleInertiaRequests**: Shares translations as Inertia props (`currentLang`, `translations`)
3. **useTranslation() Hook**: React hook for accessing translations in components
4. **LanguageSwitcher Component**: UI component for language selection
5. **Database Storage**: Translations stored in `ltm_translations` table

**When to implement**:
- Project requires multi-language support
- User mentions translations, localization, i18n, or multi-language
- Arabic or RTL language support needed
- Content needs to be managed in multiple languages

**Basic Usage Pattern**:

```tsx
// In any React component
import useTranslation from '@/hooks/useTranslation';

export default function MyComponent() {
    const t = useTranslation();
    
    return (
        <div>
            <h1>{t('welcome')}</h1>
            <p>{t('description')}</p>
        </div>
    );
}
```

**Documentation**: https://github.com/barryvdh/laravel-translation-manager

**Complete Implementation Guide**: For detailed setup including middleware, hooks, components, RTL support, and complete configuration, see [references/translation.md](references/translation.md)

### shadcn/ui Setup

When shadcn components are needed, ensure proper setup:

1. **Create components.json** (if not exists):

```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "default",
  "rsc": false,
  "tsx": true,
  "tailwind": {
    "config": "tailwind.config.js",
    "css": "resources/css/app.css",
    "baseColor": "slate",
    "cssVariables": true
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils"
  }
}
```

2. **Install components via CLI**:

```bash
npx shadcn-ui@latest add button
npx shadcn-ui@latest add form
npx shadcn-ui@latest add table
# etc.
```

3. **Access Registry Components**: When users need specific UI patterns, reference the shadcn/ui registry at https://ui.shadcn.com for free, pre-built components.

### Documentation Access Guidelines

**Always fetch latest docs when**:
- Implementing a package for the first time
- Unsure about current API or syntax
- User mentions "latest version" or "updated implementation"
- Working with features that may have changed recently

**Use web_fetch for these URLs**:
- Laravel: https://laravel.com/docs/11.x/
- Inertia.js: https://inertiajs.com/
- React: https://react.dev/
- Tailwind CSS: https://tailwindcss.com/docs/
- shadcn/ui: https://ui.shadcn.com/docs/
- Intervention Image: http://image.intervention.io/v3
- Spatie Permissions: https://spatie.be/docs/laravel-permission/v6/introduction
- Pest PHP: https://pestphp.com/docs/
- Translation Manager: https://github.com/barryvdh/laravel-translation-manager

**Example**: When asked to create a form with validation:
1. Fetch shadcn/ui form documentation
2. Fetch latest Inertia form handling docs
3. Implement using latest patterns

## Core Organization Principles

### 1. Backend/Frontend Separation

All project components follow a strict Backend/Frontend separation:

```
app/Http/Controllers/
├── Backend/          # Admin/dashboard controllers
└── Frontend/         # Public-facing controllers

resources/js/Pages/
├── Backend/          # Admin/dashboard pages
└── Frontend/         # Public-facing pages

routes/web.php
├── Route::prefix('backend')   # Backend routes
└── Route::prefix('frontend')  # Frontend routes
```

### 2. Module-Based Organization

Organize features into modules within Backend/Frontend directories:

```
resources/js/Pages/Backend/
├── Course/
│   ├── CourseIndex.tsx
│   ├── CourseCreate.tsx
│   ├── CourseEdit.tsx
│   └── CourseShow.tsx
├── Student/
│   ├── StudentIndex.tsx
│   └── StudentCreate.tsx
└── Dashboard/
    └── DashboardIndex.tsx

app/Http/Controllers/Backend/
├── CourseController.php
├── StudentController.php
└── DashboardController.php
```

## Controller Organization

### Naming Convention

Controllers must follow this pattern:

```php
// Backend controllers
app/Http/Controllers/Backend/CourseController.php
app/Http/Controllers/Backend/StudentController.php
app/Http/Controllers/Backend/OrderController.php

// Frontend controllers
app/Http/Controllers/Frontend/CourseController.php
app/Http/Controllers/Frontend/HomeController.php
app/Http/Controllers/Frontend/ContactController.php
```

### Controller Structure

```php
namespace App\Http\Controllers\Backend;

use App\Http\Controllers\Controller;
use Inertia\Inertia;

class CourseController extends Controller
{
    public function index()
    {
        return Inertia::render('Backend/Course/CourseIndex', [
            'courses' => Course::paginate(10)
        ]);
    }

    public function create()
    {
        return Inertia::render('Backend/Course/CourseCreate');
    }

    public function store(Request $request)
    {
        // Store logic
        return redirect()->route('backend.courses.index');
    }

    public function edit(Course $course)
    {
        return Inertia::render('Backend/Course/CourseEdit', [
            'course' => $course
        ]);
    }

    public function update(Request $request, Course $course)
    {
        // Update logic
        return redirect()->route('backend.courses.index');
    }

    public function destroy(Course $course)
    {
        // Delete logic
        return redirect()->route('backend.courses.index');
    }
}
```

## Page Component Organization

### Naming Convention

Page components follow this pattern:

```
Frontend/Module/ModuleAction.tsx
Backend/Module/ModuleAction.tsx
```

Examples:
```
Backend/Course/CourseIndex.tsx
Backend/Course/CourseCreate.tsx
Backend/Course/CourseEdit.tsx
Backend/Course/CourseShow.tsx

Frontend/Course/CourseIndex.tsx
Frontend/Course/CourseShow.tsx
Frontend/Home/HomeIndex.tsx
```

### Page Component Structure

```tsx
// Backend/Course/CourseIndex.tsx
import { Head } from '@inertiajs/react';
import { PageProps } from '@/types';

interface Course {
    id: number;
    title: string;
    description: string;
}

interface Props extends PageProps {
    courses: {
        data: Course[];
        links: any;
        meta: any;
    };
}

export default function CourseIndex({ courses }: Props) {
    return (
        <>
            <Head title="Courses" />
            <div className="p-6">
                <h1 className="text-2xl font-bold mb-4">Courses</h1>
                {/* Component content */}
            </div>
        </>
    );
}
```

## Route Organization

### Route Prefix and Naming

All routes use strict prefixes and naming conventions:

```php
// routes/web.php

// Backend Routes (Admin/Dashboard)
Route::prefix('backend')->name('backend.')->group(function () {
    Route::resource('courses', Backend\CourseController::class);
    Route::resource('students', Backend\StudentController::class);
    Route::resource('orders', Backend\OrderController::class);
});

// Frontend Routes (Public)
Route::prefix('frontend')->name('frontend.')->group(function () {
    Route::get('/', [Frontend\HomeController::class, 'index'])->name('home');
    Route::resource('courses', Frontend\CourseController::class)->only(['index', 'show']);
    Route::get('contact', [Frontend\ContactController::class, 'index'])->name('contact');
    Route::post('contact', [Frontend\ContactController::class, 'store'])->name('contact.store');
});
```

### Resource Route Optimization

Always use `Route::resource()` as the default. Use `only()` or `except()` to limit routes when needed:

```php
// Full resource (all 7 RESTful routes)
Route::resource('courses', Backend\CourseController::class);

// Limited to specific actions
Route::resource('courses', Frontend\CourseController::class)
    ->only(['index', 'show']);

// Exclude specific actions
Route::resource('courses', Backend\CourseController::class)
    ->except(['destroy']);
```

### Route Names Generated

With prefix and name, routes are automatically named:

```
backend.courses.index    → GET    /backend/courses
backend.courses.create   → GET    /backend/courses/create
backend.courses.store    → POST   /backend/courses
backend.courses.show     → GET    /backend/courses/{course}
backend.courses.edit     → GET    /backend/courses/{course}/edit
backend.courses.update   → PUT    /backend/courses/{course}
backend.courses.destroy  → DELETE /backend/courses/{course}

frontend.courses.index   → GET    /frontend/courses
frontend.courses.show    → GET    /frontend/courses/{course}
```

## Implementation Checklist

When creating a new module, follow this sequence:

1. **Create Controller**
   - [ ] Place in correct Backend/ or Frontend/ directory
   - [ ] Name as `ModuleController.php`
   - [ ] Implement RESTful methods
   - [ ] Use correct Inertia::render() paths

2. **Create Page Components**
   - [ ] Create module folder in Backend/ or Frontend/
   - [ ] Name components as `ModuleAction.tsx`
   - [ ] Use TypeScript interfaces
   - [ ] Import from '@inertiajs/react'

3. **Define Routes**
   - [ ] Use correct prefix ('backend' or 'frontend')
   - [ ] Use correct name prefix ('backend.' or 'frontend.')
   - [ ] Use Route::resource() by default
   - [ ] Apply only() or except() if needed

4. **Verify Structure**
   - [ ] Controller path matches route namespace
   - [ ] Page component path matches Inertia::render()
   - [ ] Route names are accessible in components

## Common Patterns

### Full CRUD Module

```php
// Controller: app/Http/Controllers/Backend/ProductController.php
namespace App\Http\Controllers\Backend;

class ProductController extends Controller {
    // Full CRUD methods
}

// Routes: routes/web.php
Route::prefix('backend')->name('backend.')->group(function () {
    Route::resource('products', Backend\ProductController::class);
});

// Pages:
// Backend/Product/ProductIndex.tsx
// Backend/Product/ProductCreate.tsx
// Backend/Product/ProductEdit.tsx
// Backend/Product/ProductShow.tsx
```

### Read-Only Frontend Module

```php
// Controller: app/Http/Controllers/Frontend/BlogController.php
namespace App\Http\Controllers\Frontend;

class BlogController extends Controller {
    public function index() { /* ... */ }
    public function show($id) { /* ... */ }
}

// Routes: routes/web.php
Route::prefix('frontend')->name('frontend.')->group(function () {
    Route::resource('blog', Frontend\BlogController::class)
        ->only(['index', 'show']);
});

// Pages:
// Frontend/Blog/BlogIndex.tsx
// Frontend/Blog/BlogShow.tsx
```

### Custom Actions with Resource Routes

```php
// Routes: routes/web.php
Route::prefix('backend')->name('backend.')->group(function () {
    Route::resource('courses', Backend\CourseController::class);
    
    // Additional custom routes after resource
    Route::post('courses/{course}/publish', [Backend\CourseController::class, 'publish'])
        ->name('courses.publish');
    Route::post('courses/{course}/duplicate', [Backend\CourseController::class, 'duplicate'])
        ->name('courses.duplicate');
});
```

## References

For detailed implementation guidance:
- [references/examples.md](references/examples.md) - Complete module implementation examples
- [references/migration-guide.md](references/migration-guide.md) - Converting existing projects to this structure
- [references/packages.md](references/packages.md) - Comprehensive guide for Tailwind, shadcn/ui, Intervention Image, Spatie Permissions, and Pest testing
- [references/translation.md](references/translation.md) - Complete translation/localization system implementation with middleware, hooks, components, and RTL support
