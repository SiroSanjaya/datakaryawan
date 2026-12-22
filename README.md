# Employee Management — Laravel

A Laravel application for managing employee records, with a simple employee directory and CRUD endpoints.

## Technology

- PHP 8.2+
- Laravel 11
- MySQL or SQLite, depending on the local database configuration
- Vite and npm for frontend assets
- PHPUnit / Pest tooling from the Laravel testing stack

## Current routes

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/` | Employee listing page |
| GET | `/employees/{id}` | Retrieve an employee |
| POST | `/employees` | Create an employee |
| PUT | `/employees/{id}` | Update an employee |
| DELETE | `/employees/{id}` | Delete an employee |
| GET | `/employees/positions` | List available positions |

The route definitions are in `routes/web.php`; the employee actions are handled by `EmployeeController`.

## Run locally

### Requirements

- PHP 8.2+
- Composer
- Node.js and npm
- A database supported by the project's Laravel configuration

### Install PHP dependencies

```bash
composer install
```

### Configure the environment

```bash
cp .env.example .env
php artisan key:generate
```

Update the database settings in `.env`, then run migrations:

```bash
php artisan migrate
```

### Install and build frontend assets

```bash
npm ci
npm run build
```

For frontend development with hot reload:

```bash
npm run dev
```

### Start Laravel

```bash
php artisan serve
```

The application is available at [http://localhost:8000](http://localhost:8000).

## Tests

```bash
php artisan test
```

## Data and security notes

- The public `karyawan.sql` keeps database structure and reference data but intentionally omits employee seed records.
- Use fictional employee data for local development and screenshots.
- Never commit `.env`, application keys, OAuth client secrets, mail credentials, or database passwords.
- Rotate credentials that may have been present in earlier public commits. Removing a file from the latest version does not remove it from Git history.
