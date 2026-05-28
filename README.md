# API-CALL

> A Laravel 11 REST API project for managing student data using SQLite as the database and Postman for testing.


## About the Project

This project is a backend REST API that performs CRUD operations on a student records system. It was built using Laravel 11 with SQLite so there's no need to set up a separate database server. The API accepts and returns JSON data and was tested using the Postman extension inside Visual Studio Code.

Each student record contains:
- `name` — full name of the student
- `email` — unique email address
- `course` — course/program enrolled in


## How to Set Up

### 1. Create the Laravel project
```bash
composer create-project laravel/laravel api-call
cd api-call
```

### 2. Set up SQLite as the database
Inside `.env`, change the database config to:
```
DB_CONNECTION=sqlite
```
Then delete the `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD` lines.

Create the SQLite file (Windows PowerShell):
```powershell
New-Item database/database.sqlite
```

### 3. Install the API package
```bash
php artisan install:api
```

### 4. Add routes to `routes/api.php`
```php
Route::get('/students', [StudentsController::class, 'index']);
Route::get('/students/{id}', [StudentsController::class, 'show']);
Route::post('/students', [StudentsController::class, 'store']);
Route::put('/students/{id}', [StudentsController::class, 'update']);
Route::patch('/students/{id}', [StudentsController::class, 'patch']);
Route::delete('/students', [StudentsController::class, 'destroyAll']);
Route::delete('/students/{id}', [StudentsController::class, 'destroy']);
```

### 5. Create the Student model
```bash
php artisan make:model Student
```
Set `$fillable` to `['name', 'email', 'course']` inside `Student.php`.

### 6. Create and run the migration
```bash
php artisan make:migration create_students_table
php artisan migrate
```

### 7. Create the controller
```bash
php artisan make:controller StudentsController
```
Add all 7 methods: `index`, `show`, `store`, `update`, `patch`, `destroy`, `destroyAll`.

### 8. Start the server
```bash
php artisan serve
```
API base URL: `http://127.0.0.1:8000/api/students`

### Sample JSON body (POST / PUT)
```json
{
    "name": "bem",
    "email": "bem123@gmail.com",
    "course": "BSIT"
}
```

## Demo

Watch the screen recording demonstration here:
👉 [Google Drive — View Recording](https://drive.google.com/file/d/1UyPnSeSy3gGzsofSRhGxngE_5raDlZFU/view?usp=sharing)

 
