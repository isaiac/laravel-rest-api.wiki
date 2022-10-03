### Requirements & Versions

| Project Version | Laravel Version | Minimum PHP Version |
|-----------------|-----------------|---------------------|
| 1.x.x           | 9.x             | 8.1.0               |
| 2.x.x           | 10.x            | 8.1.0               |

### Setup

This project setup is like any other Laravel Project.

First, update the composer with the following Composer command:

```
composer update
```

Then, generate the project's key with the following Artisan command:
```
php artisan key:generate
```

### Generate JWT Secret

To successfully use `jwts` in the project first its necessary create a jwt secret with the following Artisan command:
```
php artisan jwt:secret
```