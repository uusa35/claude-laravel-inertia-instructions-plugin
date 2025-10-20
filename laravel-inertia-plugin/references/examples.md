# Complete Implementation Examples

This document provides full implementation examples for common module patterns in Laravel Inertia React applications.

## Example 1: Full CRUD Backend Module (Course Management)

### Directory Structure
```
app/Http/Controllers/Backend/
└── CourseController.php

resources/js/Pages/Backend/Course/
├── CourseIndex.tsx
├── CourseCreate.tsx
├── CourseEdit.tsx
└── CourseShow.tsx
```

### Controller Implementation

```php
// app/Http/Controllers/Backend/CourseController.php
<?php

namespace App\Http\Controllers\Backend;

use App\Http\Controllers\Controller;
use App\Models\Course;
use Illuminate\Http\Request;
use Inertia\Inertia;

class CourseController extends Controller
{
    /**
     * Display a listing of courses.
     */
    public function index()
    {
        return Inertia::render('Backend/Course/CourseIndex', [
            'courses' => Course::with('instructor')
                ->latest()
                ->paginate(15)
        ]);
    }

    /**
     * Show the form for creating a new course.
     */
    public function create()
    {
        return Inertia::render('Backend/Course/CourseCreate', [
            'instructors' => \App\Models\User::where('role', 'instructor')->get()
        ]);
    }

    /**
     * Store a newly created course in storage.
     */
    public function store(Request $request)
    {
        $validated = $request->validate([
            'title' => 'required|string|max:255',
            'description' => 'required|string',
            'price' => 'required|numeric|min:0',
            'instructor_id' => 'required|exists:users,id',
        ]);

        Course::create($validated);

        return redirect()
            ->route('backend.courses.index')
            ->with('success', 'Course created successfully.');
    }

    /**
     * Display the specified course.
     */
    public function show(Course $course)
    {
        return Inertia::render('Backend/Course/CourseShow', [
            'course' => $course->load(['instructor', 'enrollments'])
        ]);
    }

    /**
     * Show the form for editing the specified course.
     */
    public function edit(Course $course)
    {
        return Inertia::render('Backend/Course/CourseEdit', [
            'course' => $course,
            'instructors' => \App\Models\User::where('role', 'instructor')->get()
        ]);
    }

    /**
     * Update the specified course in storage.
     */
    public function update(Request $request, Course $course)
    {
        $validated = $request->validate([
            'title' => 'required|string|max:255',
            'description' => 'required|string',
            'price' => 'required|numeric|min:0',
            'instructor_id' => 'required|exists:users,id',
        ]);

        $course->update($validated);

        return redirect()
            ->route('backend.courses.index')
            ->with('success', 'Course updated successfully.');
    }

    /**
     * Remove the specified course from storage.
     */
    public function destroy(Course $course)
    {
        $course->delete();

        return redirect()
            ->route('backend.courses.index')
            ->with('success', 'Course deleted successfully.');
    }
}
```

### Route Configuration

```php
// routes/web.php
use App\Http\Controllers\Backend;

Route::prefix('backend')->name('backend.')->middleware(['auth', 'admin'])->group(function () {
    Route::resource('courses', Backend\CourseController::class);
});
```

### Page Components

#### CourseIndex.tsx

```tsx
// resources/js/Pages/Backend/Course/CourseIndex.tsx
import { Head, Link, router } from '@inertiajs/react';
import { PageProps } from '@/types';
import { Button } from '@/components/ui/button';
import {
    Card,
    CardContent,
    CardDescription,
    CardHeader,
    CardTitle,
} from '@/components/ui/card';
import {
    Table,
    TableBody,
    TableCell,
    TableHead,
    TableHeader,
    TableRow,
} from '@/components/ui/table';
import {
    DropdownMenu,
    DropdownMenuContent,
    DropdownMenuItem,
    DropdownMenuTrigger,
} from '@/components/ui/dropdown-menu';
import { MoreHorizontal, Plus } from 'lucide-react';

interface Course {
    id: number;
    title: string;
    description: string;
    price: number;
    instructor: {
        name: string;
    };
}

interface Props extends PageProps {
    courses: {
        data: Course[];
        links: any;
        meta: any;
    };
}

export default function CourseIndex({ courses }: Props) {
    const handleDelete = (id: number) => {
        if (confirm('Are you sure you want to delete this course?')) {
            router.delete(route('backend.courses.destroy', id));
        }
    };

    return (
        <>
            <Head title="Courses" />
            
            <div className="container mx-auto py-6">
                <Card>
                    <CardHeader>
                        <div className="flex items-center justify-between">
                            <div>
                                <CardTitle className="text-2xl">Courses</CardTitle>
                                <CardDescription>
                                    Manage your course catalog
                                </CardDescription>
                            </div>
                            <Link href={route('backend.courses.create')}>
                                <Button>
                                    <Plus className="mr-2 h-4 w-4" />
                                    Create Course
                                </Button>
                            </Link>
                        </div>
                    </CardHeader>
                    <CardContent>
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
                                    {courses.data.length === 0 ? (
                                        <TableRow>
                                            <TableCell colSpan={4} className="text-center">
                                                No courses found
                                            </TableCell>
                                        </TableRow>
                                    ) : (
                                        courses.data.map((course) => (
                                            <TableRow key={course.id}>
                                                <TableCell className="font-medium">
                                                    {course.title}
                                                </TableCell>
                                                <TableCell>{course.instructor.name}</TableCell>
                                                <TableCell>${course.price}</TableCell>
                                                <TableCell className="text-right">
                                                    <DropdownMenu>
                                                        <DropdownMenuTrigger asChild>
                                                            <Button 
                                                                variant="ghost" 
                                                                className="h-8 w-8 p-0"
                                                            >
                                                                <span className="sr-only">Open menu</span>
                                                                <MoreHorizontal className="h-4 w-4" />
                                                            </Button>
                                                        </DropdownMenuTrigger>
                                                        <DropdownMenuContent align="end">
                                                            <DropdownMenuItem
                                                                onClick={() => router.get(
                                                                    route('backend.courses.show', course.id)
                                                                )}
                                                            >
                                                                View
                                                            </DropdownMenuItem>
                                                            <DropdownMenuItem
                                                                onClick={() => router.get(
                                                                    route('backend.courses.edit', course.id)
                                                                )}
                                                            >
                                                                Edit
                                                            </DropdownMenuItem>
                                                            <DropdownMenuItem
                                                                className="text-red-600"
                                                                onClick={() => handleDelete(course.id)}
                                                            >
                                                                Delete
                                                            </DropdownMenuItem>
                                                        </DropdownMenuContent>
                                                    </DropdownMenu>
                                                </TableCell>
                                            </TableRow>
                                        ))
                                    )}
                                </TableBody>
                            </Table>
                        </div>
                    </CardContent>
                </Card>
            </div>
        </>
    );
}
```

#### CourseCreate.tsx

```tsx
// resources/js/Pages/Backend/Course/CourseCreate.tsx
import { Head, useForm, Link } from '@inertiajs/react';
import { PageProps } from '@/types';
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
import {
    Select,
    SelectContent,
    SelectItem,
    SelectTrigger,
    SelectValue,
} from '@/components/ui/select';
import { ArrowLeft } from 'lucide-react';

interface Instructor {
    id: number;
    name: string;
}

interface Props extends PageProps {
    instructors: Instructor[];
}

export default function CourseCreate({ instructors }: Props) {
    const { data, setData, post, processing, errors } = useForm({
        title: '',
        description: '',
        price: '',
        instructor_id: '',
    });

    const submit: FormEventHandler = (e) => {
        e.preventDefault();
        post(route('backend.courses.store'));
    };

    return (
        <>
            <Head title="Create Course" />
            
            <div className="container mx-auto py-6">
                <div className="mb-6">
                    <Link href={route('backend.courses.index')}>
                        <Button variant="ghost" size="sm">
                            <ArrowLeft className="mr-2 h-4 w-4" />
                            Back to Courses
                        </Button>
                    </Link>
                </div>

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
                                <Label htmlFor="title">
                                    Course Title
                                    <span className="text-red-500 ml-1">*</span>
                                </Label>
                                <Input
                                    id="title"
                                    type="text"
                                    value={data.title}
                                    onChange={(e) => setData('title', e.target.value)}
                                    className={errors.title ? 'border-red-500' : ''}
                                    placeholder="e.g., Advanced React Development"
                                />
                                {errors.title && (
                                    <p className="text-sm text-red-500">{errors.title}</p>
                                )}
                            </div>

                            <div className="space-y-2">
                                <Label htmlFor="description">
                                    Description
                                    <span className="text-red-500 ml-1">*</span>
                                </Label>
                                <Textarea
                                    id="description"
                                    value={data.description}
                                    onChange={(e) => setData('description', e.target.value)}
                                    rows={4}
                                    className={errors.description ? 'border-red-500' : ''}
                                    placeholder="Describe what students will learn..."
                                />
                                {errors.description && (
                                    <p className="text-sm text-red-500">{errors.description}</p>
                                )}
                            </div>

                            <div className="space-y-2">
                                <Label htmlFor="price">
                                    Price (USD)
                                    <span className="text-red-500 ml-1">*</span>
                                </Label>
                                <Input
                                    id="price"
                                    type="number"
                                    step="0.01"
                                    value={data.price}
                                    onChange={(e) => setData('price', e.target.value)}
                                    className={errors.price ? 'border-red-500' : ''}
                                    placeholder="99.99"
                                />
                                {errors.price && (
                                    <p className="text-sm text-red-500">{errors.price}</p>
                                )}
                            </div>

                            <div className="space-y-2">
                                <Label htmlFor="instructor">
                                    Instructor
                                    <span className="text-red-500 ml-1">*</span>
                                </Label>
                                <Select
                                    value={data.instructor_id}
                                    onValueChange={(value) => setData('instructor_id', value)}
                                >
                                    <SelectTrigger 
                                        className={errors.instructor_id ? 'border-red-500' : ''}
                                    >
                                        <SelectValue placeholder="Select an instructor" />
                                    </SelectTrigger>
                                    <SelectContent>
                                        {instructors.map((instructor) => (
                                            <SelectItem 
                                                key={instructor.id} 
                                                value={instructor.id.toString()}
                                            >
                                                {instructor.name}
                                            </SelectItem>
                                        ))}
                                    </SelectContent>
                                </Select>
                                {errors.instructor_id && (
                                    <p className="text-sm text-red-500">{errors.instructor_id}</p>
                                )}
                            </div>

                            <div className="flex gap-4 pt-4">
                                <Button type="submit" disabled={processing}>
                                    {processing ? 'Creating...' : 'Create Course'}
                                </Button>
                                <Button 
                                    type="button" 
                                    variant="outline"
                                    onClick={() => window.history.back()}
                                    disabled={processing}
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

## Example 2: Frontend Read-Only Module

### Directory Structure
```
app/Http/Controllers/Frontend/
└── CourseController.php

resources/js/Pages/Frontend/Course/
├── CourseIndex.tsx
└── CourseShow.tsx
```

### Controller Implementation

```php
// app/Http/Controllers/Frontend/CourseController.php
<?php

namespace App\Http\Controllers\Frontend;

use App\Http\Controllers\Controller;
use App\Models\Course;
use Inertia\Inertia;

class CourseController extends Controller
{
    /**
     * Display a listing of published courses.
     */
    public function index()
    {
        return Inertia::render('Frontend/Course/CourseIndex', [
            'courses' => Course::with('instructor')
                ->where('published', true)
                ->latest()
                ->paginate(12)
        ]);
    }

    /**
     * Display the specified course.
     */
    public function show(Course $course)
    {
        abort_if(!$course->published, 404);

        return Inertia::render('Frontend/Course/CourseShow', [
            'course' => $course->load(['instructor', 'reviews'])
        ]);
    }
}
```

### Route Configuration

```php
// routes/web.php
use App\Http\Controllers\Frontend;

Route::prefix('frontend')->name('frontend.')->group(function () {
    Route::resource('courses', Frontend\CourseController::class)
        ->only(['index', 'show']);
});
```

## Example 3: Mixed CRUD with Custom Actions

### Controller with Custom Methods

```php
// app/Http/Controllers/Backend/OrderController.php
<?php

namespace App\Http\Controllers\Backend;

use App\Http\Controllers\Controller;
use App\Models\Order;
use Illuminate\Http\Request;
use Inertia\Inertia;

class OrderController extends Controller
{
    // Standard CRUD methods...
    
    /**
     * Mark order as shipped.
     */
    public function ship(Order $order)
    {
        $order->update(['status' => 'shipped', 'shipped_at' => now()]);

        return redirect()
            ->route('backend.orders.show', $order)
            ->with('success', 'Order marked as shipped.');
    }

    /**
     * Cancel the order.
     */
    public function cancel(Order $order)
    {
        $order->update(['status' => 'cancelled', 'cancelled_at' => now()]);

        return redirect()
            ->route('backend.orders.index')
            ->with('success', 'Order cancelled.');
    }

    /**
     * Export orders to CSV.
     */
    public function export()
    {
        // Export logic
    }
}
```

### Routes with Custom Actions

```php
// routes/web.php
Route::prefix('backend')->name('backend.')->middleware(['auth', 'admin'])->group(function () {
    // Resource routes
    Route::resource('orders', Backend\OrderController::class)
        ->except(['destroy']); // No deletion for orders
    
    // Custom actions
    Route::post('orders/{order}/ship', [Backend\OrderController::class, 'ship'])
        ->name('orders.ship');
    Route::post('orders/{order}/cancel', [Backend\OrderController::class, 'cancel'])
        ->name('orders.cancel');
    Route::get('orders/export', [Backend\OrderController::class, 'export'])
        ->name('orders.export');
});
```

## Example 4: Nested Resources

### Directory Structure
```
app/Http/Controllers/Backend/
├── CourseController.php
└── Course/
    └── LessonController.php

resources/js/Pages/Backend/Course/Lesson/
├── LessonIndex.tsx
├── LessonCreate.tsx
└── LessonEdit.tsx
```

### Controller Implementation

```php
// app/Http/Controllers/Backend/Course/LessonController.php
<?php

namespace App\Http\Controllers\Backend\Course;

use App\Http\Controllers\Controller;
use App\Models\Course;
use App\Models\Lesson;
use Illuminate\Http\Request;
use Inertia\Inertia;

class LessonController extends Controller
{
    public function index(Course $course)
    {
        return Inertia::render('Backend/Course/Lesson/LessonIndex', [
            'course' => $course,
            'lessons' => $course->lessons()->paginate(15)
        ]);
    }

    public function create(Course $course)
    {
        return Inertia::render('Backend/Course/Lesson/LessonCreate', [
            'course' => $course
        ]);
    }

    public function store(Request $request, Course $course)
    {
        $validated = $request->validate([
            'title' => 'required|string|max:255',
            'content' => 'required|string',
            'order' => 'required|integer',
        ]);

        $course->lessons()->create($validated);

        return redirect()
            ->route('backend.courses.lessons.index', $course)
            ->with('success', 'Lesson created successfully.');
    }
}
```

### Route Configuration

```php
// routes/web.php
Route::prefix('backend')->name('backend.')->middleware(['auth', 'admin'])->group(function () {
    Route::resource('courses', Backend\CourseController::class);
    
    // Nested resource
    Route::resource('courses.lessons', Backend\Course\LessonController::class)
        ->shallow(); // Use shallow routing to avoid deep nesting in URLs
});
```

## TypeScript Type Definitions

Create shared types for better type safety:

```typescript
// resources/js/types/models.ts

export interface Course {
    id: number;
    title: string;
    description: string;
    price: number;
    published: boolean;
    instructor_id: number;
    instructor?: Instructor;
    created_at: string;
    updated_at: string;
}

export interface Instructor {
    id: number;
    name: string;
    email: string;
    bio?: string;
}

export interface PaginatedData<T> {
    data: T[];
    links: {
        first: string;
        last: string;
        prev: string | null;
        next: string | null;
    };
    meta: {
        current_page: number;
        from: number;
        last_page: number;
        per_page: number;
        to: number;
        total: number;
    };
}
```

Usage in components:

```tsx
import { Course, PaginatedData } from '@/types/models';

interface Props extends PageProps {
    courses: PaginatedData<Course>;
}

export default function CourseIndex({ courses }: Props) {
    // Fully typed component
}
```
