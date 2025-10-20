# Package Implementation Guide

This document provides detailed implementation patterns for the required packages in Laravel Inertia React projects.

## Table of Contents

1. [Tailwind CSS & shadcn/ui](#tailwind-css--shadcnui)
2. [Intervention Image](#intervention-image)
3. [Spatie Laravel Permission](#spatie-laravel-permission)
4. [Pest PHP Testing](#pest-php-testing)
5. [Translation & Localization](#translation--localization)

---

## Tailwind CSS & shadcn/ui

### Initial Setup

#### 1. Install Tailwind CSS

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

#### 2. Configure Tailwind

```js
// tailwind.config.js
export default {
  content: [
    "./resources/**/*.blade.php",
    "./resources/**/*.js",
    "./resources/**/*.tsx",
    "./resources/**/*.jsx",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

#### 3. Setup shadcn/ui

```bash
npx shadcn-ui@latest init
```

This creates `components.json` automatically. Verify the configuration:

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

### Using shadcn/ui Components

#### Installing Components

```bash
# Install individual components
npx shadcn-ui@latest add button
npx shadcn-ui@latest add input
npx shadcn-ui@latest add form
npx shadcn-ui@latest add table
npx shadcn-ui@latest add dialog
npx shadcn-ui@latest add select
npx shadcn-ui@latest add card
```

#### Example: Form with shadcn Components

```tsx
// resources/js/Pages/Backend/Course/CourseCreate.tsx
import { Head, useForm } from '@inertiajs/react';
import { FormEventHandler } from 'react';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { Textarea } from '@/components/ui/textarea';
import {
  Card,
  CardContent,
  CardDescription,
  CardHeader,
  CardTitle,
} from '@/components/ui/card';

export default function CourseCreate() {
    const { data, setData, post, processing, errors } = useForm({
        title: '',
        description: '',
        price: '',
    });

    const submit: FormEventHandler = (e) => {
        e.preventDefault();
        post(route('backend.courses.store'));
    };

    return (
        <>
            <Head title="Create Course" />
            
            <div className="container mx-auto py-6">
                <Card className="max-w-2xl mx-auto">
                    <CardHeader>
                        <CardTitle>Create New Course</CardTitle>
                        <CardDescription>
                            Add a new course to your platform
                        </CardDescription>
                    </CardHeader>
                    <CardContent>
                        <form onSubmit={submit} className="space-y-6">
                            <div className="space-y-2">
                                <Label htmlFor="title">Course Title</Label>
                                <Input
                                    id="title"
                                    value={data.title}
                                    onChange={(e) => setData('title', e.target.value)}
                                    className={errors.title ? 'border-red-500' : ''}
                                />
                                {errors.title && (
                                    <p className="text-sm text-red-500">{errors.title}</p>
                                )}
                            </div>

                            <div className="space-y-2">
                                <Label htmlFor="description">Description</Label>
                                <Textarea
                                    id="description"
                                    value={data.description}
                                    onChange={(e) => setData('description', e.target.value)}
                                    rows={4}
                                    className={errors.description ? 'border-red-500' : ''}
                                />
                                {errors.description && (
                                    <p className="text-sm text-red-500">{errors.description}</p>
                                )}
                            </div>

                            <div className="space-y-2">
                                <Label htmlFor="price">Price</Label>
                                <Input
                                    id="price"
                                    type="number"
                                    step="0.01"
                                    value={data.price}
                                    onChange={(e) => setData('price', e.target.value)}
                                    className={errors.price ? 'border-red-500' : ''}
                                />
                                {errors.price && (
                                    <p className="text-sm text-red-500">{errors.price}</p>
                                )}
                            </div>

                            <div className="flex gap-4">
                                <Button type="submit" disabled={processing}>
                                    Create Course
                                </Button>
                                <Button 
                                    type="button" 
                                    variant="outline"
                                    onClick={() => window.history.back()}
                                >
                                    Cancel
                                </Button>
                            </div>
                        </form>
                    </CardContent>
                </Card>
            </div>
        </>
    );
}
```

#### Example: Data Table with shadcn

```tsx
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from '@/components/ui/table';
import { Button } from '@/components/ui/button';
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from '@/components/ui/dropdown-menu';
import { MoreHorizontal } from 'lucide-react';

export default function CourseTable({ courses }) {
    return (
        <div className="rounded-md border">
            <Table>
                <TableHeader>
                    <TableRow>
                        <TableHead>Title</TableHead>
                        <TableHead>Instructor</TableHead>
                        <TableHead>Price</TableHead>
                        <TableHead className="text-right">Actions</TableHead>
                    </TableRow>
                </TableHeader>
                <TableBody>
                    {courses.map((course) => (
                        <TableRow key={course.id}>
                            <TableCell className="font-medium">{course.title}</TableCell>
                            <TableCell>{course.instructor.name}</TableCell>
                            <TableCell>${course.price}</TableCell>
                            <TableCell className="text-right">
                                <DropdownMenu>
                                    <DropdownMenuTrigger asChild>
                                        <Button variant="ghost" className="h-8 w-8 p-0">
                                            <MoreHorizontal className="h-4 w-4" />
                                        </Button>
                                    </DropdownMenuTrigger>
                                    <DropdownMenuContent align="end">
                                        <DropdownMenuItem>View</DropdownMenuItem>
                                        <DropdownMenuItem>Edit</DropdownMenuItem>
                                        <DropdownMenuItem className="text-red-600">
                                            Delete
                                        </DropdownMenuItem>
                                    </DropdownMenuContent>
                                </DropdownMenu>
                            </TableCell>
                        </TableRow>
                    ))}
                </TableBody>
            </Table>
        </div>
    );
}
```

---

## Intervention Image

### Installation & Setup

```bash
composer require intervention/image
```

### Configuration

```php
// config/app.php
'providers' => [
    // ...
    Intervention\Image\ImageServiceProvider::class,
],

'aliases' => [
    // ...
    'Image' => Intervention\Image\Facades\Image::class,
],
```

Publish configuration:

```bash
php artisan vendor:publish --provider="Intervention\Image\ImageServiceProviderLaravelRecent"
```

### Common Use Cases

#### 1. Image Upload with Optimization

```php
// app/Http/Controllers/Backend/CourseController.php
use Intervention\Image\Facades\Image;

public function store(Request $request)
{
    $validated = $request->validate([
        'title' => 'required|string|max:255',
        'image' => 'required|image|mimes:jpeg,png,jpg,gif|max:2048',
    ]);

    // Handle image upload
    if ($request->hasFile('image')) {
        $image = $request->file('image');
        $filename = time() . '_' . $image->getClientOriginalName();
        
        // Optimize and resize
        $img = Image::make($image->getRealPath());
        $img->resize(800, 600, function ($constraint) {
            $constraint->aspectRatio();
            $constraint->upsize();
        });
        
        // Save optimized image
        $img->save(storage_path('app/public/courses/' . $filename), 80);
        
        $validated['image'] = $filename;
    }

    Course::create($validated);

    return redirect()->route('backend.courses.index');
}
```

#### 2. Create Multiple Image Sizes (Thumbnails)

```php
use Intervention\Image\Facades\Image;

class ImageService
{
    public function processUpload($file, $path = 'images')
    {
        $filename = time() . '_' . uniqid() . '.' . $file->getClientOriginalExtension();
        
        $sizes = [
            'original' => [1920, 1080],
            'large' => [1200, 800],
            'medium' => [800, 600],
            'thumbnail' => [300, 200],
        ];
        
        $paths = [];
        
        foreach ($sizes as $size => $dimensions) {
            $img = Image::make($file->getRealPath());
            
            $img->resize($dimensions[0], $dimensions[1], function ($constraint) {
                $constraint->aspectRatio();
                $constraint->upsize();
            });
            
            $sizePath = "{$path}/{$size}";
            Storage::makeDirectory("public/{$sizePath}");
            
            $img->save(storage_path("app/public/{$sizePath}/{$filename}"), 80);
            
            $paths[$size] = "{$sizePath}/{$filename}";
        }
        
        return $paths;
    }
}
```

#### 3. Image Optimization Service

```php
// app/Services/ImageOptimizationService.php
namespace App\Services;

use Intervention\Image\Facades\Image;
use Illuminate\Support\Facades\Storage;

class ImageOptimizationService
{
    public function optimize($imagePath, $quality = 80)
    {
        $img = Image::make(storage_path('app/public/' . $imagePath));
        
        // Optimize
        $img->encode(null, $quality);
        
        // Save back
        $img->save(storage_path('app/public/' . $imagePath));
        
        return $imagePath;
    }
    
    public function createThumbnail($imagePath, $width = 200, $height = 200)
    {
        $img = Image::make(storage_path('app/public/' . $imagePath));
        
        $img->fit($width, $height);
        
        $thumbnailPath = str_replace('.', '_thumb.', $imagePath);
        $img->save(storage_path('app/public/' . $thumbnailPath), 80);
        
        return $thumbnailPath;
    }
    
    public function watermark($imagePath, $watermarkPath)
    {
        $img = Image::make(storage_path('app/public/' . $imagePath));
        $watermark = Image::make(storage_path('app/public/' . $watermarkPath));
        
        // Position watermark at bottom-right
        $img->insert($watermark, 'bottom-right', 10, 10);
        
        $img->save(storage_path('app/public/' . $imagePath));
        
        return $imagePath;
    }
}
```

#### 4. Usage in Controller

```php
use App\Services\ImageOptimizationService;

class CourseController extends Controller
{
    protected $imageService;
    
    public function __construct(ImageOptimizationService $imageService)
    {
        $this->imageService = $imageService;
    }
    
    public function store(Request $request)
    {
        $validated = $request->validate([
            'title' => 'required|string',
            'image' => 'required|image',
        ]);
        
        if ($request->hasFile('image')) {
            $file = $request->file('image');
            $path = $file->store('courses', 'public');
            
            // Optimize the uploaded image
            $this->imageService->optimize($path);
            
            // Create thumbnail
            $thumbnailPath = $this->imageService->createThumbnail($path);
            
            $validated['image'] = $path;
            $validated['thumbnail'] = $thumbnailPath;
        }
        
        Course::create($validated);
        
        return redirect()->route('backend.courses.index');
    }
}
```

---

## Spatie Laravel Permission

### Installation

```bash
composer require spatie/laravel-permission
```

### Setup

```bash
# Publish configuration and migrations
php artisan vendor:publish --provider="Spatie\Permission\PermissionServiceProvider"

# Run migrations
php artisan migrate
```

### Configuration

```php
// config/permission.php
return [
    'models' => [
        'permission' => Spatie\Permission\Models\Permission::class,
        'role' => Spatie\Permission\Models\Role::class,
    ],
    
    'table_names' => [
        'roles' => 'roles',
        'permissions' => 'permissions',
        'model_has_permissions' => 'model_has_permissions',
        'model_has_roles' => 'model_has_roles',
        'role_has_permissions' => 'role_has_permissions',
    ],
];
```

### User Model Setup

```php
// app/Models/User.php
use Spatie\Permission\Traits\HasRoles;

class User extends Authenticatable
{
    use HasRoles;
    
    // ... rest of the model
}
```

### Creating Roles and Permissions

#### Database Seeder

```php
// database/seeders/RolePermissionSeeder.php
namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Spatie\Permission\Models\Role;
use Spatie\Permission\Models\Permission;

class RolePermissionSeeder extends Seeder
{
    public function run()
    {
        // Create permissions
        $permissions = [
            'courses-create',
            'courses-read',
            'courses-update',
            'courses-delete',
            'students-create',
            'students-read',
            'students-update',
            'students-delete',
        ];
        
        foreach ($permissions as $permission) {
            Permission::create(['name' => $permission]);
        }
        
        // Create roles and assign permissions
        $admin = Role::create(['name' => 'admin']);
        $admin->givePermissionTo(Permission::all());
        
        $instructor = Role::create(['name' => 'instructor']);
        $instructor->givePermissionTo([
            'courses-create',
            'courses-read',
            'courses-update',
            'students-read',
        ]);
        
        $student = Role::create(['name' => 'student']);
        $student->givePermissionTo([
            'courses-read',
        ]);
    }
}
```

### Usage in Controllers

#### Checking Permissions

```php
// app/Http/Controllers/Backend/CourseController.php
class CourseController extends Controller
{
    public function __construct()
    {
        // Check permissions in constructor
        $this->middleware('permission:courses-read')->only(['index', 'show']);
        $this->middleware('permission:courses-create')->only(['create', 'store']);
        $this->middleware('permission:courses-update')->only(['edit', 'update']);
        $this->middleware('permission:courses-delete')->only(['destroy']);
    }
    
    public function index()
    {
        // This will only be accessible to users with 'courses-read' permission
        $courses = Course::paginate(15);
        
        return Inertia::render('Backend/Course/CourseIndex', [
            'courses' => $courses,
            'can' => [
                'create' => auth()->user()->can('courses-create'),
                'update' => auth()->user()->can('courses-update'),
                'delete' => auth()->user()->can('courses-delete'),
            ],
        ]);
    }
}
```

#### In Blade/Inertia

```tsx
// resources/js/Pages/Backend/Course/CourseIndex.tsx
interface Props extends PageProps {
    courses: PaginatedData<Course>;
    can: {
        create: boolean;
        update: boolean;
        delete: boolean;
    };
}

export default function CourseIndex({ courses, can }: Props) {
    return (
        <div>
            {can.create && (
                <Link href={route('backend.courses.create')}>
                    <Button>Create Course</Button>
                </Link>
            )}
            
            <Table>
                {/* ... table content ... */}
                {can.update && <Button>Edit</Button>}
                {can.delete && <Button>Delete</Button>}
            </Table>
        </div>
    );
}
```

### Route Protection

```php
// routes/web.php
Route::prefix('backend')->name('backend.')->middleware(['auth'])->group(function () {
    
    // Protected by role
    Route::middleware(['role:admin'])->group(function () {
        Route::resource('users', Backend\UserController::class);
    });
    
    // Protected by permission
    Route::middleware(['permission:courses-create'])->group(function () {
        Route::get('courses/create', [Backend\CourseController::class, 'create'])
            ->name('courses.create');
    });
    
    // Multiple permissions (OR)
    Route::middleware(['permission:courses-read|courses-update'])->group(function () {
        Route::resource('courses', Backend\CourseController::class);
    });
});
```

### Assigning Roles to Users

```php
// Assign role
$user->assignRole('admin');
$user->assignRole(['instructor', 'content-creator']);

// Remove role
$user->removeRole('admin');

// Sync roles (remove all current roles and assign new ones)
$user->syncRoles(['admin', 'instructor']);

// Check if user has role
if ($user->hasRole('admin')) {
    // ...
}

// Check if user has any of these roles
if ($user->hasAnyRole(['admin', 'instructor'])) {
    // ...
}

// Check if user has all roles
if ($user->hasAllRoles(['admin', 'instructor'])) {
    // ...
}
```

### Assigning Permissions

```php
// Give permission to user
$user->givePermissionTo('courses-create');

// Revoke permission
$user->revokePermissionTo('courses-create');

// Give permission to role
$role = Role::findByName('instructor');
$role->givePermissionTo('courses-create');

// Check permission
if ($user->can('courses-create')) {
    // ...
}
```

---

## Pest PHP Testing

### Installation

```bash
composer require pestphp/pest --dev --with-all-dependencies
composer require pestphp/pest-plugin-laravel --dev
php artisan pest:install
```

### Configuration

```php
// tests/Pest.php
uses(Tests\TestCase::class)->in('Feature');

// Add custom expectations or helpers
expect()->extend('toBeValidEmail', function () {
    return $this->toMatch('/^[\w\-\.]+@([\w\-]+\.)+[\w\-]{2,4}$/');
});
```

### Writing Tests

#### Feature Test Example

```php
// tests/Feature/Backend/CourseTest.php
use App\Models\Course;
use App\Models\User;

it('displays courses list', function () {
    $user = User::factory()->create();
    $courses = Course::factory()->count(3)->create();
    
    $this->actingAs($user)
        ->get(route('backend.courses.index'))
        ->assertStatus(200)
        ->assertInertia(fn ($page) => 
            $page->component('Backend/Course/CourseIndex')
                ->has('courses.data', 3)
        );
});

it('can create a course', function () {
    $user = User::factory()->create();
    
    $courseData = [
        'title' => 'Test Course',
        'description' => 'Test Description',
        'price' => 99.99,
    ];
    
    $this->actingAs($user)
        ->post(route('backend.courses.store'), $courseData)
        ->assertRedirect(route('backend.courses.index'));
    
    $this->assertDatabaseHas('courses', [
        'title' => 'Test Course',
    ]);
});

it('requires authentication to access courses', function () {
    $this->get(route('backend.courses.index'))
        ->assertRedirect(route('login'));
});

it('validates course creation data', function () {
    $user = User::factory()->create();
    
    $this->actingAs($user)
        ->post(route('backend.courses.store'), [])
        ->assertSessionHasErrors(['title', 'description', 'price']);
});
```

#### Using Datasets

```php
// tests/Feature/Backend/CourseValidationTest.php
dataset('invalid_course_data', [
    'missing title' => [['description' => 'Test', 'price' => 99], 'title'],
    'missing description' => [['title' => 'Test', 'price' => 99], 'description'],
    'invalid price' => [['title' => 'Test', 'description' => 'Test', 'price' => -10], 'price'],
    'price too high' => [['title' => 'Test', 'description' => 'Test', 'price' => 100000], 'price'],
]);

it('validates course data', function ($data, $errorField) {
    $user = User::factory()->create();
    
    $this->actingAs($user)
        ->post(route('backend.courses.store'), $data)
        ->assertSessionHasErrors($errorField);
})->with('invalid_course_data');
```

#### Permission Tests

```php
// tests/Feature/Backend/CoursePermissionTest.php
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

beforeEach(function () {
    Permission::create(['name' => 'courses-create']);
    Permission::create(['name' => 'courses-read']);
    Permission::create(['name' => 'courses-update']);
    Permission::create(['name' => 'courses-delete']);
    
    $this->adminRole = Role::create(['name' => 'admin']);
    $this->adminRole->givePermissionTo(['courses-create', 'courses-read', 'courses-update', 'courses-delete']);
    
    $this->studentRole = Role::create(['name' => 'student']);
    $this->studentRole->givePermissionTo(['courses-read']);
});

it('allows admin to create courses', function () {
    $admin = User::factory()->create();
    $admin->assignRole('admin');
    
    $this->actingAs($admin)
        ->get(route('backend.courses.create'))
        ->assertStatus(200);
});

it('denies student from creating courses', function () {
    $student = User::factory()->create();
    $student->assignRole('student');
    
    $this->actingAs($student)
        ->get(route('backend.courses.create'))
        ->assertStatus(403);
});
```

#### Testing with Factories

```php
// database/factories/CourseFactory.php
namespace Database\Factories;

use Illuminate\Database\Eloquent\Factories\Factory;

class CourseFactory extends Factory
{
    public function definition()
    {
        return [
            'title' => $this->faker->sentence(),
            'description' => $this->faker->paragraph(),
            'price' => $this->faker->randomFloat(2, 10, 500),
            'published' => $this->faker->boolean(),
        ];
    }
    
    public function published()
    {
        return $this->state(fn (array $attributes) => [
            'published' => true,
        ]);
    }
}

// Usage in tests
it('shows only published courses', function () {
    Course::factory()->count(3)->published()->create();
    Course::factory()->count(2)->create(['published' => false]);
    
    $response = $this->get(route('frontend.courses.index'));
    
    $response->assertInertia(fn ($page) => 
        $page->has('courses.data', 3)
    );
});
```

### Best Practices

1. **Use descriptive test names**: Write tests that read like sentences
2. **One assertion per test** (when practical)
3. **Use beforeEach for common setup**
4. **Leverage datasets for testing multiple scenarios**
5. **Test happy paths and edge cases**
6. **Mock external services**

```php
// Good test organization
describe('Course Management', function () {
    describe('Creation', function () {
        it('creates a course with valid data', function () {
            // ...
        });
        
        it('validates required fields', function () {
            // ...
        });
    });
    
    describe('Authorization', function () {
        it('requires authentication', function () {
            // ...
        });
        
        it('checks permissions', function () {
            // ...
        });
    });
});
```

---

## Quick Reference

### Package Versions (Always use latest)

```json
{
  "dependencies": {
    "@inertiajs/react": "^1.0",
    "react": "^18.0",
    "tailwindcss": "^3.4"
  },
  "devDependencies": {
    "typescript": "^5.0"
  }
}
```

```json
{
  "require": {
    "intervention/image": "^3.0",
    "spatie/laravel-permission": "^6.0"
  },
  "require-dev": {
    "pestphp/pest": "^2.0",
    "pestphp/pest-plugin-laravel": "^2.0"
  }
}
```

### Common Commands

```bash
# shadcn
npx shadcn-ui@latest add [component]

# Intervention Image
composer require intervention/image

# Spatie Permission
php artisan permission:create-permission "permission-name"
php artisan permission:create-role "role-name"

# Pest
php artisan pest:install
php artisan test --parallel
./vendor/bin/pest --coverage

# Translation Manager
composer require barryvdh/laravel-translation-manager
php artisan vendor:publish --provider="Barryvdh\TranslationManager\ManagerServiceProvider"
php artisan migrate
```

---

## Translation & Localization

### Overview

For multi-language support, this project uses **barryvdh/laravel-translation-manager** which provides:
- Database-driven translation storage
- Web-based translation management UI
- Support for multiple languages (English, Arabic, etc.)
- RTL/LTR support
- Seamless integration with Inertia.js and React

### Quick Start

```bash
# Install the package
composer require barryvdh/laravel-translation-manager

# Publish configuration and migrations
php artisan vendor:publish --provider="Barryvdh\TranslationManager\ManagerServiceProvider"

# Run migrations (creates ltm_translations table)
php artisan migrate
```

### Basic Usage in React Components

```tsx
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

### Key Components

1. **SetLocale Middleware**: Handles language detection and session persistence
2. **HandleInertiaRequests**: Shares translations via Inertia props
3. **useTranslation Hook**: React hook for accessing translations
4. **LanguageSwitcher Component**: UI for changing languages

### Language Switching

```tsx
import { router } from '@inertiajs/react';

// Switch to Arabic
router.post(route('lang', 'ar'));

// Switch to English
router.post(route('lang', 'en'));
```

### Managing Translations

Access the translation manager UI at: `/translations` (requires authentication)

Through the UI you can:
- Add new translation keys
- Edit existing translations
- Import/export translations
- Manage multiple languages
- See translation usage

### RTL Support

For right-to-left languages like Arabic:

```html
<!-- In app.blade.php -->
<html dir="{{ app()->getLocale() === 'ar' ? 'rtl' : 'ltr' }}">
```

```tsx
// Use directional Tailwind classes
<div className="ms-4 me-2">  {/* Instead of ml-4 mr-2 */}
    Content
</div>
```

### Complete Implementation Guide

For detailed setup including:
- SetLocale middleware implementation
- Inertia.js integration
- useTranslation hook code
- LanguageSwitcher component
- Database schema and seeders
- RTL configuration
- Best practices and troubleshooting

**See**: [references/translation.md](translation.md)

This comprehensive guide includes all copy-paste ready code, complete setup instructions, and production examples.

### Resources

- **Package Repository**: https://github.com/barryvdh/laravel-translation-manager
- **Laravel Localization**: https://laravel.com/docs/localization
- **Inertia.js Shared Data**: https://inertiajs.com/shared-data

