# Food Delivery API (DRF Task)

### Description

The **Food Delivery API** is a backend project built with **Django REST Framework (DRF)** that allows users to **browse restaurants, order food, manage carts, and track food deliveries** with other users.  

Each user can:
- **Register and log in** using JWT authentication.
- **Browse restaurants and food menus**.
- **Add, edit, or remove food items** from cart.
- **Place food orders** and track order status.
- Optionally, view delivery progress and payment status.

The main goal of this task is to evaluate your understanding of:
- RESTful API design and endpoint structuring  
- Authentication and permissions using JWT  
- Model relationships (`OneToMany`, `ForeignKey`, `OneToOne`)  
- Serialization, validation, and clean code structure in DRF  

This project should demonstrate your ability to write **clean, modular, and maintainable Django REST code** while following best practices for API development.

## API Endpoints

Below is the list of endpoints required for the Food Delivery API.

---

### Authentication
| Endpoint | Method | Description | Auth |
|-----------|---------|-------------|------|
| `/auth/register/` | `POST` | Register a new user | ❌ |
| `/auth/login/` | `POST` | Obtain JWT access and refresh tokens | ❌ |
| `/auth/refresh/` | `POST` | Refresh JWT access token | ❌ |

---

### Restaurants
| Endpoint | Method | Description | Auth |
|-----------|---------|-------------|------|
| `/restaurants/` | `GET` | List all restaurants | ✅ |
| `/restaurants/` | `POST` | Create a new restaurant | ✅ |
| `/restaurants/{id}/` | `GET` | Retrieve details of a specific restaurant | ✅ |
| `/restaurants/{id}/` | `PUT` | Update a restaurant | ✅ |
| `/restaurants/{id}/` | `DELETE` | Delete a restaurant | ✅ |

---

### Food Categories
| Endpoint | Method | Description | Auth |
|-----------|---------|-------------|------|
| `/categories/` | `GET` | List all food categories | ✅ |
| `/categories/` | `POST` | Create a new food category | ✅ |
| `/categories/{id}/` | `GET` | Retrieve details of a specific category | ✅ |
| `/categories/{id}/` | `PUT` | Update a category | ✅ |
| `/categories/{id}/` | `DELETE` | Delete a category | ✅ |

---

### Food Items
| Endpoint | Method | Description | Auth |
|-----------|---------|-------------|------|
| `/foods/` | `GET` | List all food items | ✅ |
| `/foods/` | `POST` | Create a new food item | ✅ |
| `/foods/{id}/` | `GET` | Retrieve details of a specific food item | ✅ |
| `/foods/{id}/` | `PUT` | Update a food item | ✅ |
| `/foods/{id}/` | `PATCH` | Partially update a food item | ✅ |
| `/foods/{id}/` | `DELETE` | Delete a food item | ✅ |

---

### Cart
| Endpoint | Method | Description | Auth |
|-----------|---------|-------------|------|
| `/cart/` | `GET` | View customer cart | ✅ |
| `/cart/add/` | `POST` | Add food item to cart | ✅ |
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

### Delivery Tracking
| Endpoint | Method | Description | Auth |
|-----------|---------|-------------|------|
| `/tracking/{id}/` | `GET` | Track delivery status | ✅ |

---

### Optional Filters (Bonus)
| Parameter | Example | Description |
|------------|----------|-------------|
| `?search=burger` | `/foods/?search=burger` | Search food items by title |
| `?category=1` | `/foods/?category=1` | Filter food items by category |
| `?restaurant=2` | `/foods/?restaurant=2` | Filter food items by restaurant |
| `?is_available=true` | `/foods/?is_available=true` | Filter available food items |

---

✅ **Note:**
- All authenticated routes require a valid JWT token in the `Authorization` header:


## 📄 Deliverables

Your submission should include the following:

1. **Functional Django REST API**
   - Implements all core endpoints for authentication, restaurants, food items, carts, and orders.
   - Proper use of serializers, models, and permissions.

2. **Clean Project Structure**
   - Organized into apps (e.g., `users`, `restaurants`, `foods`, `orders`, `cart`).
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
   - Correct relationships between `Restaurant`, `FoodItem`, `Cart`, `Order`, and `Customer` models.

7. **Custom Permissions**
   - Only authenticated users can place orders.
   - Only admins can create or delete restaurants and food items.

8. **Optional Enhancements (Bonus Points)**
   - Payment integration.
   - Filtering/search functionality.
   - Pagination for large food menus.
   - Image uploads for food items.
   - Unit tests for critical endpoints.

---

** Tip:** Ensure your API runs smoothly after a fresh `git clone`, `pip install -r requirements.txt`, and `python manage.py runserver` this will be used for review.
