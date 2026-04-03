# API Documentation
## Book Donation Management System

**Base URL**: `http://localhost:3000/api`

---

## Table of Contents
1. [User Registration](#user-registration)
2. [Book Donation](#book-donation)
3. [Get All Books](#get-all-books)
4. [Get Specific Book](#get-specific-book)
5. [Get Users](#get-users)
6. [Get Statistics](#get-statistics)
7. [Error Codes](#error-codes)

---

## User Registration

### Endpoint
```
POST /api/register
```

### Description
Register a new user to the platform.

### Request Headers
```
Content-Type: application/json
```

### Request Body
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "+1-555-0123"
}
```

### Request Fields
| Field | Type | Required | Validation |
|-------|------|----------|-----------|
| name | string | Yes | 3+ characters, letters and spaces only |
| email | string | Yes | Valid email format |
| phone | string | Yes | 10+ digits (with optional formatting) |

### Success Response (201)
```json
{
  "message": "User registered successfully",
  "user": {
    "id": "1234567890",
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "+1-555-0123",
    "registeredAt": "2026-03-28T10:30:00.000Z"
  }
}
```

### Error Responses

**400 - Missing Fields**
```json
{
  "error": "All fields are required"
}
```

**400 - Invalid Email**
```json
{
  "error": "Invalid email format"
}
```

**400 - Invalid Phone**
```json
{
  "error": "Invalid phone format"
}
```

**400 - Duplicate Email**
```json
{
  "error": "Email already registered"
}
```

**500 - Server Error**
```json
{
  "error": "Internal server error"
}
```

### cURL Example
```bash
curl -X POST http://localhost:3000/api/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "+1-555-0123"
  }'
```

---

## Book Donation

### Endpoint
```
POST /api/donate
```

### Description
Submit a book donation to the platform.

### Request Headers
```
Content-Type: application/json
```

### Request Body
```json
{
  "donorName": "Jane Smith",
  "donorEmail": "jane@example.com",
  "bookTitle": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "category": "Fiction",
  "condition": "Like New",
  "description": "Excellent condition, only read once"
}
```

### Request Fields
| Field | Type | Required | Validation |
|-------|------|----------|-----------|
| donorName | string | Yes | 3+ characters |
| donorEmail | string | Yes | Valid email format |
| bookTitle | string | Yes | 3+ characters |
| author | string | Yes | 3+ characters |
| category | string | Yes | Must be valid category |
| condition | string | Yes | Must be valid condition |
| description | string | No | Max 500 characters |

### Valid Categories
```
Fiction, Non-Fiction, Science, History, Biography, Mystery, Romance, 
Self-Help, Technology, Children, Educational, Poetry, Other
```

### Valid Conditions
```
New, Like New, Good, Fair, Used
```

### Success Response (201)
```json
{
  "message": "Book donated successfully",
  "book": {
    "id": "1234567891",
    "donorName": "Jane Smith",
    "donorEmail": "jane@example.com",
    "bookTitle": "The Great Gatsby",
    "author": "F. Scott Fitzgerald",
    "category": "Fiction",
    "condition": "Like New",
    "description": "Excellent condition, only read once",
    "donatedAt": "2026-03-28T11:45:00.000Z"
  }
}
```

### Error Responses

**400 - Missing Required Fields**
```json
{
  "error": "All required fields must be provided"
}
```

**400 - Invalid Email**
```json
{
  "error": "Invalid email format"
}
```

**400 - Invalid Category**
```json
{
  "error": "Invalid category"
}
```

**400 - Invalid Condition**
```json
{
  "error": "Invalid condition"
}
```

### cURL Example
```bash
curl -X POST http://localhost:3000/api/donate \
  -H "Content-Type: application/json" \
  -d '{
    "donorName": "Jane Smith",
    "donorEmail": "jane@example.com",
    "bookTitle": "The Great Gatsby",
    "author": "F. Scott Fitzgerald",
    "category": "Fiction",
    "condition": "Like New",
    "description": "Excellent condition"
  }'
```

---

## Get All Books

### Endpoint
```
GET /api/books
```

### Description
Retrieve all donated books from the system.

### Query Parameters
None

### Success Response (200)
```json
[
  {
    "id": "1234567891",
    "donorName": "Jane Smith",
    "donorEmail": "jane@example.com",
    "bookTitle": "The Great Gatsby",
    "author": "F. Scott Fitzgerald",
    "category": "Fiction",
    "condition": "Like New",
    "description": "Excellent condition",
    "donatedAt": "2026-03-28T11:45:00.000Z"
  },
  {
    "id": "1234567892",
    "donorName": "John Doe",
    "donorEmail": "john@example.com",
    "bookTitle": "1984",
    "author": "George Orwell",
    "category": "Fiction",
    "condition": "Good",
    "description": "Dystopian novel",
    "donatedAt": "2026-03-28T12:00:00.000Z"
  }
]
```

### Error Response (500)
```json
{
  "error": "Internal server error"
}
```

### cURL Example
```bash
curl -X GET http://localhost:3000/api/books
```

### JavaScript Example
```javascript
fetch('http://localhost:3000/api/books')
  .then(response => response.json())
  .then(books => console.log(books))
  .catch(error => console.error(error));
```

---

## Get Specific Book

### Endpoint
```
GET /api/books/:id
```

### Description
Retrieve a specific book by its ID.

### URL Parameters
| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | The unique book ID |

### Success Response (200)
```json
{
  "id": "1234567891",
  "donorName": "Jane Smith",
  "donorEmail": "jane@example.com",
  "bookTitle": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "category": "Fiction",
  "condition": "Like New",
  "description": "Excellent condition",
  "donatedAt": "2026-03-28T11:45:00.000Z"
}
```

### Error Responses

**404 - Book Not Found**
```json
{
  "error": "Book not found"
}
```

### cURL Example
```bash
curl -X GET http://localhost:3000/api/books/1234567891
```

---

## Get Users

### Endpoint
```
GET /api/users
```

### Description
Retrieve all registered users (Admin endpoint).

### Success Response (200)
```json
[
  {
    "id": "1234567890",
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "+1-555-0123",
    "registeredAt": "2026-03-28T10:30:00.000Z"
  },
  {
    "id": "1234567891",
    "name": "Jane Smith",
    "email": "jane@example.com",
    "phone": "+1-555-0124",
    "registeredAt": "2026-03-28T11:30:00.000Z"
  }
]
```

### cURL Example
```bash
curl -X GET http://localhost:3000/api/users
```

---

## Get Statistics

### Endpoint
```
GET /api/stats
```

### Description
Retrieve platform statistics and metadata.

### Success Response (200)
```json
{
  "totalUsers": 10,
  "totalBooks": 25,
  "categories": 12,
  "conditions": ["New", "Like New", "Good", "Fair", "Used"]
}
```

### Response Fields
| Field | Type | Description |
|-------|------|-------------|
| totalUsers | number | Total registered users |
| totalBooks | number | Total donated books |
| categories | number | Number of unique categories |
| conditions | array | Available book conditions |

### cURL Example
```bash
curl -X GET http://localhost:3000/api/stats
```

---

## Error Codes

### HTTP Status Codes
| Code | Meaning | Description |
|------|---------|-------------|
| 200 | OK | Request successful |
| 201 | Created | Resource created successfully |
| 400 | Bad Request | Invalid request format or validation error |
| 404 | Not Found | Resource not found |
| 500 | Server Error | Internal server error |

### Common Error Messages
| Message | Cause | Solution |
|---------|-------|----------|
| "All fields are required" | Missing required field | Check all required fields are provided |
| "Invalid email format" | Email doesn't match pattern | Use valid email like: user@example.com |
| "Invalid phone format" | Phone too short or invalid | Use 10+ digit phone number |
| "Email already registered" | Email exists in database | Use different email |
| "Invalid category" | Category not in approved list | Use one of valid categories |
| "Invalid condition" | Condition not in approved list | Use: New, Like New, Good, Fair, or Used |
| "Internal server error" | Server-side issue | Check server is running, retry request |
| "Endpoint not found" | Wrong URL path | Check API endpoint is correct |

---

## Rate Limiting

Currently: No rate limiting implemented

## CORS Configuration

Allowed Origins: `localhost:3000`

Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS

---

## Response Format

All responses are in JSON format.

### Success Response Format
```json
{
  "message": "Operation successful",
  "data": { /* ... */ }
}
```

### Error Response Format
```json
{
  "error": "Error description"
}
```

---

## Data Retention

- User data: Stored indefinitely in users.json
- Book data: Stored indefinitely in books.json
- No automatic cleanup implemented

---

## Testing Tools

### Postman
1. Create new collection "BookDonate API"
2. Add requests for each endpoint
3. Test with provided examples

### cURL (Command Line)
```bash
# Register
curl -X POST http://localhost:3000/api/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Test","email":"test@test.com","phone":"1234567890"}'

# Donate
curl -X POST http://localhost:3000/api/donate \
  -H "Content-Type: application/json" \
  -d '{"donorName":"Test","donorEmail":"test@test.com","bookTitle":"Test","author":"Author","category":"Fiction","condition":"New"}'

# Get Books
curl -X GET http://localhost:3000/api/books
```

### JavaScript Fetch
```javascript
// Register
const response = await fetch('http://localhost:3000/api/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    name: 'Test',
    email: 'test@test.com',
    phone: '1234567890'
  })
});

const data = await response.json();
console.log(data);
```

---

## Version History

- **v1.0.0** (2026-03-28) - Initial release
  - User registration
  - Book donation
  - Book listing
  - Filtering
  - Statistics

---

## Support

For API support or questions, contact: info@bookdonate.com

Last Updated: March 28, 2026
