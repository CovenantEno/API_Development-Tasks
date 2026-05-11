# Hospital Management API (DRF Task)

### Description

The **Hospital Management API** is a backend project built with **Django REST Framework (DRF)** that allows users to **manage doctors, patients, appointments, medical records, and prescriptions** efficiently.  

Each user can:
- **Register and log in** using JWT authentication.
- **Manage doctors and patient records**.
- **Book and manage appointments** from cart.
- **Create prescriptions and medical records** and manage payments.
- Optionally, track appointment and treatment status.

The main goal of this task is to evaluate your understanding of:
- RESTful API design and endpoint structuring  
- Authentication and permissions using JWT  
- Model relationships (`OneToMany`, `ForeignKey`, `OneToOne`)  
- Serialization, validation, and clean code structure in DRF  

This project should demonstrate your ability to write **clean, modular, and maintainable Django REST code** while following best practices for API development.

## API Endpoints

Below is the list of endpoints required for the Hospital Management API.

---

### Authentication
| Endpoint | Method | Description | Auth |
|-----------|---------|-------------|------|
| `/auth/register/` | `POST` | Register a new user | ❌ |
| `/auth/login/` | `POST` | Obtain JWT access and refresh tokens | ❌ |
| `/auth/refresh/` | `POST` | Refresh JWT access token | ❌ |

---

### Categories
| Endpoint | Method | Description | Auth |
|-----------|---------|-------------|------|
| `/categories/` | `GET` | List all categories | ✅ |
| `/categories/` | `POST` | Create a new category | ✅ |
| `/categories/{id}/` | `GET` | Retrieve details of a specific category | ✅ |
| `/categories/{id}/` | `PUT` | Update a category | ✅ |
| `/categories/{id}/` | `DELETE` | Delete a category | ✅ |

---

### Products
| Endpoint | Method | Description | Auth |
|-----------|---------|-------------|------|
| `/products/` | `GET` | List all products | ✅ |
| `/products/` | `POST` | Create a new product | ✅ |
| `/products/{id}/` | `GET` | Retrieve details of a specific product | ✅ |
| `/products/{id}/` | `PUT` | Update a product | ✅ |
| `/products/{id}/` | `PATCH` | Partially update a product | ✅ |
| `/products/{id}/` | `DELETE` | Delete a product | ✅ |

---

### Cart
| Endpoint | Method | Description | Auth |
|-----------|---------|-------------|------|
| `/cart/` | `GET` | View customer cart | ✅ |
| `/cart/add/` | `POST` | Add product to cart | ✅ |
| `/cart/update/{id}/` | `PATCH` | Update cart item quantity | ✅ |
| `/cart/remove/{id}/` | `DELETE` | Remove a cart item | ✅ |
| `/cart/clear/` | `DELETE` | Clear all cart items | ✅ |

---

### Orders
| Endpoint | Method | Description | Auth |
|-----------|---------|-------------|------|
| `/orders/` | `GET` | List all customer orders | ✅ |
| `/orders/` | `POST` | Place a new order | ✅ |
| `/orders/{id}/` | `GET` | Retrieve details of a specific order | ✅ |
| `/orders/{id}/status/` | `PATCH` | Update order status | ✅ |
| `/orders/{id}/cancel/` | `PATCH` | Cancel an order | ✅ |

---

### Payments
| Endpoint | Method | Description | Auth |
|-----------|---------|-------------|------|
| `/payments/` | `GET` | List all payments | ✅ |
| `/payments/` | `POST` | Make payment | ✅ |

---

### Optional Filters (Bonus)
| Parameter | Example | Description |
|------------|----------|-------------|
| `?search=laptop` | `/products/?search=laptop` | Search products by title |
| `?category=1` | `/products/?category=1` | Filter products by category |
| `?in_stock=true` | `/products/?in_stock=true` | Filter available products |

---

✅ **Note:**
- All authenticated routes require a valid JWT token in the `Authorization` header:


## 📄 Deliverables

Your submission should include the following:

1. **Functional Django REST API**
   - Implements all core endpoints for authentication, doctors, patients, and appointments.
   - Proper use of serializers, models, and permissions.

2. **Clean Project Structure**
   - Organized into apps (e.g., `users`, `doctors`, `patients`, `appointments`, `records`).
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
   - Correct relationships between `Doctor`, `Patient`, `Appointment`, `Prescription`, and `MedicalRecord` models.

7. **Custom Permissions**
   - Only authenticated users can place orders.
   - Only admins can create or delete products and categories.

8. **Optional Enhancements (Bonus Points)**
   - Payment integration.
   - Filtering/search functionality.
   - Pagination for large product lists.
   - Image uploads for products.
   - Unit tests for critical endpoints.

---

** Tip:** Ensure your API runs smoothly after a fresh `git clone`, `pip install -r requirements.txt`, and `python manage.py runserver` this will be used for review.
