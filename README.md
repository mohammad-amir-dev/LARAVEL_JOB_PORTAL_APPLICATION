# Job Portal Application

## Overview

A full-stack Job Portal web application developed using Laravel, PHP, MySQL, Bootstrap, and JavaScript. The platform connects job seekers and employers by providing an easy-to-use interface for job posting, job searching, and application management.

## Features

### For Job Seekers

* User Registration and Login
* Profile Management
* Browse and Search Jobs
* Filter Jobs by Category and Location
* Apply for Jobs Online
* View Applied Jobs

### For Employers

* Employer Registration and Login
* Create and Manage Company Profile
* Post New Jobs
* Edit and Delete Job Listings
* View Job Applications
* Manage Posted Jobs

### Admin Features

* Dashboard Management
* Manage Users and Employers
* Manage Job Listings
* Monitor Platform Activities

## Tech Stack

* Backend: Laravel, PHP
* Frontend: HTML, CSS, Bootstrap, JavaScript
* Database: MySQL
* Authentication: Laravel Authentication

## Screenshots

### Home Page

<img width="1919" height="915" alt="Screenshot (110)" src="https://github.com/user-attachments/assets/ec322c1b-81b2-4e1d-876d-685377b04b64" />


### Job Listings

<img width="1907" height="940" alt="Screenshot (111)" src="https://github.com/user-attachments/assets/b20eefc2-9a52-4316-a22f-9e7804afa193" />


### Job Details Page

<img width="1887" height="949" alt="Screenshot (112)" src="https://github.com/user-attachments/assets/837bcb1a-3168-48f0-b141-40cc6f5da61a" />


### Login Page

<img width="1920" height="936" alt="Screenshot (113)" src="https://github.com/user-attachments/assets/a302bbca-9eaf-4e66-8a62-b50f50aca9f5" />


### Ragister Page

<img width="1917" height="966" alt="Screenshot (114)" src="https://github.com/user-attachments/assets/31091ecf-0125-4fe1-b91e-5c90851786f9" />

### Categories Pages

<img width="1903" height="993" alt="Screenshot (115)" src="https://github.com/user-attachments/assets/c1ea8809-95de-4dc2-934d-3eb6e352d235" />

### Latest Job Sectio

<img width="1920" height="997" alt="Screenshot (116)" src="https://github.com/user-attachments/assets/29f3acb7-d08f-46a5-9d35-1f6daaf39ea1" />

## Installation

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/job-portal.git
cd job-portal
```

### 2. Install Dependencies

```bash
composer install
npm install
```

### 3. Configure Environment File

```bash
cp .env.example .env
```

### 4. Generate Application Key

```bash
php artisan key:generate
```

### 5. Configure Database Settings

Update the `.env` file with your database credentials:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=job_portal
DB_USERNAME=root
DB_PASSWORD=
```

### 6. Run Database Migrations

```bash
php artisan migrate
```

### 7. Create Storage Link

```bash
php artisan storage:link
```

### 8. Build Frontend Assets

```bash
npm run build
```

For development:

```bash
npm run dev
```

### 9. Start the Development Server

```bash
php artisan serve
```

Open your browser and visit:

```text
http://127.0.0.1:8000
```




## Project Highlights

* Responsive and user-friendly interface
* Secure authentication and authorization
* Role-based access control
* Dynamic job management system
* Real-world recruitment workflow implementation

## Author

Mohammad Amir







<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Laravel

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel has the most extensive and thorough [documentation](https://laravel.com/docs) and video tutorial library of all modern web application frameworks, making it a breeze to get started with the framework.

You may also try the [Laravel Bootcamp](https://bootcamp.laravel.com), where you will be guided through building a modern Laravel application from scratch.

If you don't feel like reading, [Laracasts](https://laracasts.com) can help. Laracasts contains over 2000 video tutorials on a range of topics including Laravel, modern PHP, unit testing, and JavaScript. Boost your skills by digging into our comprehensive video library.

## Laravel Sponsors

We would like to extend our thanks to the following sponsors for funding Laravel development. If you are interested in becoming a sponsor, please visit the [Laravel Partners program](https://partners.laravel.com).

### Premium Partners

- **[Vehikl](https://vehikl.com/)**
- **[Tighten Co.](https://tighten.co)**
- **[WebReinvent](https://webreinvent.com/)**
- **[Kirschbaum Development Group](https://kirschbaumdevelopment.com)**
- **[64 Robots](https://64robots.com)**
- **[Curotec](https://www.curotec.com/services/technologies/laravel/)**
- **[Cyber-Duck](https://cyber-duck.co.uk)**
- **[DevSquad](https://devsquad.com/hire-laravel-developers)**
- **[Jump24](https://jump24.co.uk)**
- **[Redberry](https://redberry.international/laravel/)**
- **[Active Logic](https://activelogic.com)**
- **[byte5](https://byte5.de)**
- **[OP.GG](https://op.gg)**

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
