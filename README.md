# AdDU Alumni Web Management System

A comprehensive web-based platform designed to facilitate engagement, networking, and communication between alumni, students, and educational institutions.

## 📋 Project Overview

The Alumni Web Management System is a Capstone Project that aims to create a centralized platform for managing alumni relations, facilitating career networking opportunities, and maintaining lasting connections between graduates and their alma mater.

## ✨ Upcoming/Proposed Features

- **User Management**
  - Alumni registration and profile management
  - Role-based access control (Admin, Alumni, Student)
  - Authentication and authorization

- **Networking & Communication**
  - Alumni directory with search and filtering
  - Messaging and connection requests
  - Discussion forums and community boards

- **Events Management**
  - Create and manage alumni events
  - Event registration and attendance tracking
  - Calendar integration

- **Career Services**
  - Job posting and opportunity board
  - Mentorship program management
  - Career resources and guidance

- **News & Updates**
  - Announcement system
  - News feed for institutional updates
  - Alumni success stories

## 🛠️ Planned Technology Stack

### Framework
- **Laravel** - PHP web application framework
- **Blade** - Laravel's templating engine

### Frontend
- HTML5, CSS3, JavaScript
- **Bootstrap** or **Tailwind CSS** (for styling)
- **Alpine.js** or **Vue.js** (for interactivity)

### Backend
- **PHP** (8.1+)
- **Laravel** (10.x or 11.x)
- **Composer** - Dependency management

### Database
- **MySQL** or **PostgreSQL**
- **Eloquent ORM** - Laravel's database layer

### Additional Tools
- **Laravel Mix** or **Vite** - Asset compilation
- **Laravel Sanctum** or **Laravel Passport** - API authentication
- **Laravel Mail** - Email services
- **Queue System** - Background job processing

## 🚀 Getting Started

### Prerequisites

- **PHP** >= 8.1
- **Composer** - PHP dependency manager
- **Node.js** >= 16.x and npm (for frontend assets)
- **MySQL** >= 8.0 or **PostgreSQL** >= 13
- **Web Server** - Apache or Nginx (or use Laravel's built-in server for development)

### Installation

```bash
# Clone the repository
git clone https://github.com/dnpimperio/Capstone-Alumni-Web-Lab.git

# Navigate to project directory
cd Capstone-Alumni-Web-Lab

# Install PHP dependencies
composer install

# Install frontend dependencies
npm install

# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate

# Configure your database settings in .env file
# DB_CONNECTION=mysql
# DB_HOST=127.0.0.1
# DB_PORT=3306
# DB_DATABASE=alumni_system
# DB_USERNAME=your_username
# DB_PASSWORD=your_password

# Run database migrations
php artisan migrate

# (Optional) Seed the database with sample data
php artisan db:seed

# Build frontend assets
npm run dev

# Start the development server
php artisan serve
```

The application should be available at `http://localhost:8000`

## 📁 Project Structure

[To Be Added]

## 🤝 Contributing

This is a Capstone Project. Contributions are managed by the project team members.

## 📝 Development Workflow

1. Create a feature branch from `main`
2. Make your changes
3. Test thoroughly
4. Submit a pull request
5. Code review and merge

## 🧪 Testing

```bash
# Run PHPUnit tests
php artisan test

# Run specific test file
php artisan test --filter=TestClassName

# Run tests with coverage
php artisan test --coverage
```

## 📄 License

[To Be Added]

## 📞 Contact

For questions or support, please contact:
- Project Repository: [https://github.com/Co-bie/Capstone-Alumni-Web](https://github.com/Co-bie/Capstone-Alumni-Web)

## 🙏 Acknowledgments

[To Be Added]

---

**Note:** This project is currently under active development as part of a Capstone Project.
