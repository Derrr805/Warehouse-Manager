# Simple Authentication & CRUD Demo – Documentation

## Overview

This Laravel project demonstrates a basic authentication system (register, login, logout) and CRUD (Create, Read, Update, Delete) operations for a simple `items` table. The UI is styled with simple CSS for clarity and usability.

---

## Table of Contents

- [Features](#features)
- [Setup & Installation](#setup--installation)
- [Database Structure](#database-structure)
- [Routes](#routes)
- [Controllers](#controllers)
  - [AuthController](#authcontroller)
  - [ItemController](#itemcontroller)
- [Models](#models)
  - [User](#user)
  - [Item](#item)
- [Views](#views)
  - [Register](#register-view)
  - [Login](#login-view)
  - [Main CRUD Page](#main-crud-page)
- [Session & Security](#session--security)
- [Customization](#customization)
- [License](#license)

---

## Features

- User registration, login, and logout (session-based).
- Only authenticated users can access the CRUD page.
- CRUD operations for `items` (add, edit, delete, list).
- Simple, clean UI with basic CSS.
- Fully documented and easy to extend.

---

## Setup & Installation

1. **Clone the repository** and install dependencies:
   ```bash
   composer install
   npm install && npm run build
   ```

2. **Configure your `.env` file** for your database.

3. **Run migrations** to create the necessary tables:
   ```bash
   php artisan migrate
   ```

4. **Serve the application:**
   ```bash
   php artisan serve
   ```

5. Visit [http://localhost:8000](http://localhost:8000) in your browser.

---

## Database Structure

- **users**: Stores user credentials (name, email, password).
- **items**: Stores items for CRUD operations (id, name, description, timestamps).

Migration for `items`:
```php
Schema::create('items', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->text('description')->nullable();
    $table->timestamps();
});
```

---

## Routes

Defined in `routes/web.php`:

```php
// Authentication
Route::get('/register', [AuthController::class, 'showRegister'])->name('register');
Route::post('/register', [AuthController::class, 'register']);
Route::get('/', [AuthController::class, 'showLogin'])->name('login');
Route::post('/login', [AuthController::class, 'login']);
Route::post('/logout', [AuthController::class, 'logout'])->name('logout');

// CRUD
Route::get('/main', [ItemController::class, 'index'])->name('main');
Route::post('/items', [ItemController::class, 'store'])->name('items.store');
Route::post('/items/{id}/update', [ItemController::class, 'update'])->name('items.update');
Route::post('/items/{id}/delete', [ItemController::class, 'destroy'])->name('items.destroy');
```

---

## Controllers

### AuthController (`app/Http/Controllers/AuthController.php`)

Handles user registration, login, and logout.

- `showRegister()`: Shows the registration form.
- `register(Request $request)`: Validates and creates a new user, logs them in via session.
- `showLogin()`: Shows the login form.
- `login(Request $request)`: Validates credentials, logs in user via session.
- `logout(Request $request)`: Logs out the user by clearing the session.

**Key logic:**
- Uses session (`$request->session()->put('user_id', $user->id)`) to track authentication.
- Passwords are hashed using `bcrypt()`.

---

### ItemController (`app/Http/Controllers/ItemController.php`)

Handles CRUD operations for items.

- `index(Request $request)`: Lists all items, only if user is authenticated.
- `store(Request $request)`: Adds a new item.
- `update(Request $request, $id)`: Updates an existing item.
- `destroy(Request $request, $id)`: Deletes an item.

**Key logic:**
- All methods check for authentication via session (`$request->session()->has('user_id')`).
- Uses Eloquent for database operations.

---

## Models

### User (`app/Models/User.php`)

- Standard Laravel user model.
- `$fillable` includes `name`, `email`, `password` for mass assignment.

### Item (`app/Models/Item.php`)

- Represents the `items` table.
- `$fillable` includes `name`, `description` for mass assignment.

---

## Views

All views use simple, modern CSS for clarity.

### Register View (`resources/views/auth/register.blade.php`)

- Form for name, email, password, and password confirmation.
- Displays validation errors.
- Link to login page.

### Login View (`resources/views/auth/login.blade.php`)

- Form for email and password.
- Displays validation errors.
- Link to registration page.

### Main CRUD Page (`resources/views/main.blade.php`)

- Lists all items in a table.
- Form to add new items.
- Inline forms to update or delete each item.
- Logout button.
- Shows a message if no items exist.

---

## Session & Security

- Authentication is handled via Laravel's session system.
- Passwords are securely hashed.
- All CRUD operations are protected and require authentication.

---

## Customization

- To add more fields to items, update the migration, model, controller, and views accordingly.
- To add more user features, extend the `User` model and `AuthController`.

---

## License

This project is open-sourced under the [MIT license](https://opensource.org/licenses/MIT).

---

**For any questions or improvements, feel free to open an issue or contribute!** 