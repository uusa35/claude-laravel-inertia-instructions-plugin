# Migration Guide

This guide helps you convert an existing Laravel Inertia React project to follow the Backend/Frontend organizational structure.

## Pre-Migration Checklist

Before starting the migration:

- [ ] Backup your project or commit all changes
- [ ] Ensure all tests are passing
- [ ] Document any custom route names used in your application
- [ ] List all controllers and their corresponding views
- [ ] Identify which controllers are for backend (admin) vs frontend (public)

## Migration Steps

### Step 1: Analyze Existing Structure

First, audit your current project structure:

```bash
# List all controllers
find app/Http/Controllers -name "*.php"

# List all Inertia pages
find resources/js/Pages -name "*.tsx" -o -name "*.jsx"

# List all routes
php artisan route:list
```

Categorize each controller/page as either:
- **Backend**: Admin panel, dashboard, management features
- **Frontend**: Public-facing, user-accessible features

### Step 2: Create New Directory Structure

Create the new Backend/Frontend directories:

```bash
# Controllers
mkdir -p app/Http/Controllers/Backend
mkdir -p app/Http/Controllers/Frontend

# Pages
mkdir -p resources/js/Pages/Backend
mkdir -p resources/js/Pages/Frontend
```

### Step 3: Migrate Controllers

For each controller, follow this process:

#### Example: Before

```
app/Http/Controllers/
├── CourseController.php
├── AdminCourseController.php
└── DashboardController.php
```

#### Example: After

```
app/Http/Controllers/
├── Backend/
│   ├── CourseController.php
│   └── DashboardController.php
└── Frontend/
    └── CourseController.php
```

#### Migration Process

1. **Move the file to the appropriate directory:**

```bash
# For backend/admin controllers
mv app/Http/Controllers/AdminCourseController.php app/Http/Controllers/Backend/CourseController.php

# For frontend controllers
mv app/Http/Controllers/CourseController.php app/Http/Controllers/Frontend/CourseController.php
```

2. **Update the namespace in the controller file:**

```php
// Before
namespace App\Http\Controllers;

// After (Backend)
namespace App\Http\Controllers\Backend;

// After (Frontend)
namespace App\Http\Controllers\Frontend;
```

3. **Update Inertia::render() paths:**

```php
// Before
return Inertia::render('Courses/Index');

// After (Backend)
return Inertia::render('Backend/Course/CourseIndex');

// After (Frontend)
return Inertia::render('Frontend/Course/CourseIndex');
```

### Step 4: Migrate Page Components

For each page component:

1. **Create module directories:**

```bash
# For a Course module in backend
mkdir -p resources/js/Pages/Backend/Course

# For a Course module in frontend
mkdir -p resources/js/Pages/Frontend/Course
```

2. **Move and rename files:**

```bash
# Before: resources/js/Pages/Courses/Index.tsx
# After: resources/js/Pages/Backend/Course/CourseIndex.tsx

mv resources/js/Pages/Courses/Index.tsx resources/js/Pages/Backend/Course/CourseIndex.tsx
mv resources/js/Pages/Courses/Create.tsx resources/js/Pages/Backend/Course/CourseCreate.tsx
mv resources/js/Pages/Courses/Edit.tsx resources/js/Pages/Backend/Course/CourseEdit.tsx
```

3. **Update imports in page components** (if they reference each other):

```tsx
// Before
import Layout from '@/Layouts/AdminLayout';

// After (no change needed unless the layout moved)
import Layout from '@/Layouts/AdminLayout';
```

### Step 5: Update Routes

This is the most critical step. Update your `routes/web.php` file:

#### Before

```php
Route::middleware(['auth'])->group(function () {
    Route::resource('courses', CourseController::class);
    Route::get('dashboard', [DashboardController::class, 'index']);
});

Route::get('/', [HomeController::class, 'index']);
Route::get('courses', [PublicCourseController::class, 'index']);
```

#### After

```php
use App\Http\Controllers\Backend;
use App\Http\Controllers\Frontend;

// Backend Routes
Route::prefix('backend')->name('backend.')->middleware(['auth', 'admin'])->group(function () {
    Route::get('dashboard', [Backend\DashboardController::class, 'index'])->name('dashboard');
    Route::resource('courses', Backend\CourseController::class);
});

// Frontend Routes
Route::prefix('frontend')->name('frontend.')->group(function () {
    Route::get('/', [Frontend\HomeController::class, 'index'])->name('home');
    Route::resource('courses', Frontend\CourseController::class)->only(['index', 'show']);
});
```

### Step 6: Update Route References

Search and replace all route references in your codebase:

```bash
# Find all route() calls
grep -r "route(" resources/js/
```

Update route names throughout your application:

```tsx
// Before
<Link href={route('courses.index')}>

// After (Backend)
<Link href={route('backend.courses.index')}>

// After (Frontend)
<Link href={route('frontend.courses.index')}>
```

Use search and replace carefully:

```bash
# In your code editor, search for:
route('courses.
route('dashboard

# Replace with:
route('backend.courses.
route('backend.dashboard
```

### Step 7: Update Redirects in Controllers

Update all `redirect()->route()` calls:

```php
// Before
return redirect()->route('courses.index');

// After (Backend)
return redirect()->route('backend.courses.index');

// After (Frontend)
return redirect()->route('frontend.courses.index');
```

### Step 8: Update Middleware References

If you have route-specific middleware, ensure they're still applied:

```php
Route::prefix('backend')->name('backend.')->middleware(['auth', 'admin'])->group(function () {
    // All routes here have auth and admin middleware
});

Route::prefix('frontend')->name('frontend.')->group(function () {
    // Public routes, add auth where needed
    Route::middleware(['auth'])->group(function () {
        Route::get('profile', [Frontend\ProfileController::class, 'index'])->name('profile');
    });
});
```

### Step 9: Update Authorization Policies

If you're using Laravel policies, update any route name checks:

```php
// In your policies
public function view(User $user, Course $course)
{
    // Update any route name references if needed
    return true;
}
```

### Step 10: Test Everything

After migration:

1. **Test all routes:**
```bash
php artisan route:list --path=backend
php artisan route:list --path=frontend
```

2. **Check for broken links:**
```bash
# Run your test suite
php artisan test

# Or manually test each page
```

3. **Verify redirects:**
- Test all form submissions
- Test all success/error redirects
- Test authentication flows

4. **Check console for errors:**
- Open browser dev tools
- Navigate through all pages
- Look for 404s or route errors

## Common Migration Issues

### Issue 1: Old Route Names Still Referenced

**Problem:** Some files still use old route names.

**Solution:**
```bash
# Search for any remaining old route references
grep -r "route('courses\." resources/js/
grep -r "route('courses\." app/Http/Controllers/

# Update them to include the prefix
```

### Issue 2: Nested Resource Routes

**Problem:** Deeply nested routes like `courses/{course}/lessons/{lesson}/edit`

**Solution:** Use shallow routing:
```php
Route::resource('courses.lessons', Backend\Course\LessonController::class)->shallow();

// This generates:
// courses/{course}/lessons (nested)
// lessons/{lesson}/edit (shallow)
```

### Issue 3: Custom Route Names

**Problem:** You have custom route names that don't follow the resource pattern.

**Solution:** Add them explicitly with the prefix:
```php
Route::prefix('backend')->name('backend.')->group(function () {
    Route::post('courses/{course}/publish', [Backend\CourseController::class, 'publish'])
        ->name('courses.publish');
});
```

### Issue 4: API Routes

**Problem:** You have API routes mixed with web routes.

**Solution:** Keep API routes separate and don't add the prefix:
```php
// routes/api.php
Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('courses', Api\CourseController::class);
});
```

## Migration Checklist

Use this checklist to track your progress:

### Controllers
- [ ] All controllers moved to Backend/ or Frontend/
- [ ] All namespaces updated
- [ ] All Inertia::render() paths updated
- [ ] All redirect()->route() calls updated

### Pages
- [ ] All pages moved to Backend/ or Frontend/ directories
- [ ] Files renamed to ModuleAction.tsx format
- [ ] All route() calls updated in components
- [ ] All Link components use correct routes

### Routes
- [ ] routes/web.php organized with prefixes
- [ ] All routes have proper name prefixes
- [ ] Resource routes use Route::resource()
- [ ] Middleware applied correctly

### Testing
- [ ] All routes listed correctly (php artisan route:list)
- [ ] All pages render without errors
- [ ] All forms submit successfully
- [ ] All redirects work correctly
- [ ] Navigation works throughout the app
- [ ] Test suite passes

## Rollback Plan

If you need to rollback the migration:

1. **Git reset** (if using git):
```bash
git reset --hard HEAD
```

2. **Manual rollback** (if not using git):
- Restore the backup you made
- Or reverse the steps above in opposite order

## Post-Migration Optimization

After successful migration:

1. **Remove old directories:**
```bash
# Only after verifying everything works
rm -rf resources/js/Pages/Courses  # Example old directory
```

2. **Update documentation:**
- Update README with new structure
- Document the new routing conventions
- Create a guide for new developers

3. **Establish conventions:**
- Create a PR template requiring Backend/Frontend organization
- Add linting rules if needed
- Update team documentation

## Example: Complete Module Migration

### Before Migration

```
app/Http/Controllers/AdminCourseController.php
resources/js/Pages/Admin/Courses/Index.tsx
resources/js/Pages/Admin/Courses/Create.tsx

Route::get('admin/courses', [AdminCourseController::class, 'index'])->name('admin.courses');
```

### After Migration

```
app/Http/Controllers/Backend/CourseController.php
resources/js/Pages/Backend/Course/CourseIndex.tsx
resources/js/Pages/Backend/Course/CourseCreate.tsx

Route::prefix('backend')->name('backend.')->group(function () {
    Route::resource('courses', Backend\CourseController::class);
});
```

### Changes Made

1. **Controller:**
   - Moved to `Backend/` directory
   - Renamed from `AdminCourseController` to `CourseController`
   - Updated namespace to `App\Http\Controllers\Backend`
   - Updated Inertia paths to `Backend/Course/Course*`

2. **Pages:**
   - Moved from `Admin/Courses/` to `Backend/Course/`
   - Renamed from `Index.tsx` to `CourseIndex.tsx`
   - Updated all `route()` calls to use `backend.courses.*`

3. **Routes:**
   - Changed from individual routes to resource route
   - Added `backend` prefix and name
   - Route name changed from `admin.courses` to `backend.courses.index`

This standardization makes the codebase more consistent and easier to maintain.
