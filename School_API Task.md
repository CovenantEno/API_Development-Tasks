# School Management API (DRF Task)

### Description

The **School Management API** is a backend project built with **Django REST Framework (DRF)** that allows schools to **manage students, teachers, courses, enrollments, and results** efficiently.  

Each user can:
- **Register and log in** using JWT authentication.
- **Manage students and teachers**.
- **Create and manage courses**.
- **Enroll students into courses**.
- Optionally, manage results and attendance records.

The main goal of this task is to evaluate your understanding of:
- RESTful API design and endpoint structuring  
- Authentication and permissions using JWT  
- Model relationships (`OneToMany`, `ForeignKey`, `OneToOne`)  
- Serialization, validation, and clean code structure in DRF  

This project should demonstrate your ability to write **clean, modular, and maintainable Django REST code** while following best practices for API development.

## API Endpoints

Below is the list of endpoints required for the School Management API.

---

### Authentication
| Endpoint | Method | Description | Auth |
|-----------|---------|-------------|------|
| `/auth/register/` | `POST` | Register a new user | ❌ |
| `/auth/login/` | `POST` | Obtain JWT access and refresh tokens | ❌ |
| `/auth/refresh/` | `POST` | Refresh JWT access token | ❌ |

---

### Students
| Endpoint | Method | Description | Auth |
|-----------|---------|-------------|------|
| `/students/` | `GET` | List all students | ✅ |
| `/students/` | `POST` | Create a new student | ✅ |
| `/students/{id}/` | `GET` | Retrieve details of a specific student | ✅ |
| `/students/{id}/` | `PUT` | Update a student | ✅ |
| `/students/{id}/` | `DELETE` | Delete a student | ✅ |

---

### Teachers
| Endpoint | Method | Description | Auth |
|-----------|---------|-------------|------|
| `/teachers/` | `GET` | List all teachers | ✅ |
| `/teachers/` | `POST` | Create a new teacher | ✅ |
| `/teachers/{id}/` | `GET` | Retrieve details of a specific teacher | ✅ |
| `/teachers/{id}/` | `PUT` | Update a teacher | ✅ |
| `/teachers/{id}/` | `DELETE` | Delete a teacher | ✅ |

---

### Courses
| Endpoint | Method | Description | Auth |
|-----------|---------|-------------|------|
| `/courses/` | `GET` | List all courses | ✅ |
| `/courses/` | `POST` | Create a new course | ✅ |
| `/courses/{id}/` | `GET` | Retrieve details of a specific course | ✅ |
| `/courses/{id}/` | `PUT` | Update a course | ✅ |
| `/courses/{id}/` | `DELETE` | Delete a course | ✅ |

---

### Results
| Endpoint | Method | Description | Auth |
|-----------|---------|-------------|------|
| `/results/` | `GET` | List all results | ✅ |
| `/results/` | `POST` | Create a new result | ✅ |

---

### Optional Filters (Bonus)
| Parameter | Example | Description |
|------------|----------|-------------|
| `?search=john` | `/students/?search=john` | Search students by name |
| `?course=2` | `/students/?course=2` | Filter students by course |

---

**Note:**
- All authenticated routes require a valid JWT token in the `Authorization` header:


## 📄 Deliverables

Your submission should include the following:

1. **Functional Django REST API**
   - Implements all core endpoints for authentication, students, teachers, courses, and results.
   - Proper use of serializers, models, and permissions.

2. **Clean Project Structure**
   - Organized into apps (e.g., `users`, `students`, `teachers`, `courses`, `results`).
   - Follows Django and DRF best practices (e.g., `serializers.py`, `views.py`, `urls.py`, `permissions.py`).

3. **README.md**
   - Setup instructions (how to run migrations and start the server).
   - List of all available API endpoints with their methods and descriptions.
   - Any environment variable or dependency requirements.

4. **Postman Collection or API Documentation**
   - Exported `.json` file or Swagger/OpenAPI docs to test all endpoints.

5. **Proper Use of Authentication**
   - JWT-based authentication implemented via `djangorestframework-simplejwt`.

6. **Database Relationships**
   - Correct relationships between `Student`, `Teacher`, `Course`, and `Result` models.

7. **Custom Permissions**
   - Only authenticated users can manage records.
   - Only admins can create or delete courses and teachers.

8. **Optional Enhancements (Bonus Points)**
   - Attendance management.
   - Filtering/search functionality.
   - Pagination.
   - Student profile image uploads.
   - Unit tests for critical endpoints.

---

** Tip:** Ensure your API runs smoothly after a fresh `git clone`, `pip install -r requirements.txt`, and `python manage.py runserver` this will be used for review.
