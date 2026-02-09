# User CRUD API 👥

A complete REST API for User CRUD operations built with Express.js and MongoDB.

## 📋 Features

- ✅ Create, Read, Update, Delete (CRUD) operations
- ✅ Input validation with detailed error messages
- ✅ Proper HTTP status codes
- ✅ MongoDB integration with Mongoose
- ✅ Email uniqueness validation
- ✅ Comprehensive error handling
- ✅ RESTful API design
- ✅ Clean project structure

## 🏗️ Project Structure

```
user-crud-api/
├── config/
│   └── database.js          # MongoDB connection configuration
├── controllers/
│   └── userController.js    # Business logic for CRUD operations
├── models/
│   └── User.js              # Mongoose User schema and model
├── routes/
│   └── userRoutes.js        # API route definitions
├── .env                     # Environment variables
├── .gitignore              # Git ignore file
├── package.json            # Project dependencies
├── server.js               # Main application entry point
└── README.md               # This file
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- Postman (for testing)

### Installation

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Configure Environment Variables**
   
   Edit `.env` file and update MongoDB connection string:
   
   For **Local MongoDB**:
   ```env
   MONGODB_URI=mongodb://localhost:27017/user_crud_db
   ```
   
   For **MongoDB Atlas** (Cloud):
   ```env
   MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/user_crud_db?retryWrites=true&w=majority
   ```

3. **Start MongoDB** (if using local)
   ```bash
   mongod
   ```

4. **Run the Server**
   
   Development mode (with auto-restart):
   ```bash
   npm run dev
   ```
   
   Production mode:
   ```bash
   npm start
   ```

5. **Verify Server is Running**
   
   Open browser or Postman and visit: `http://localhost:5000`
   
   You should see:
   ```json
   {
     "success": true,
     "message": "User CRUD API is running!",
     "version": "1.0.0",
     "endpoints": { ... }
   }
   ```

## 📡 API Endpoints

Base URL: `http://localhost:5000/api/users`

### 1. Create User
**POST** `/api/users`

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "age": 25,
  "phone": "1234567890",
  "address": "123 Main St, City"
}
```

**Response (201):**
```json
{
  "success": true,
  "message": "User created successfully",
  "data": {
    "id": "65f7e8c9d123456789abcdef",
    "name": "John Doe",
    "email": "john@example.com",
    "age": 25,
    "phone": "1234567890",
    "address": "123 Main St, City",
    "isActive": true,
    "createdAt": "2024-01-15T10:30:00.000Z",
    "updatedAt": "2024-01-15T10:30:00.000Z"
  }
}
```

### 2. Get All Users
**GET** `/api/users`

**Response (200):**
```json
{
  "success": true,
  "count": 2,
  "data": [
    {
      "id": "65f7e8c9d123456789abcdef",
      "name": "John Doe",
      "email": "john@example.com",
      "age": 25,
      ...
    },
    {
      "id": "65f7e8c9d123456789abcdeg",
      "name": "Jane Smith",
      "email": "jane@example.com",
      "age": 30,
      ...
    }
  ]
}
```

### 3. Get User by ID
**GET** `/api/users/:id`

**Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "65f7e8c9d123456789abcdef",
    "name": "John Doe",
    "email": "john@example.com",
    "age": 25,
    ...
  }
}
```

### 4. Update User
**PUT** `/api/users/:id`

**Request Body:** (all fields optional)
```json
{
  "name": "John Updated",
  "age": 26,
  "isActive": false
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "User updated successfully",
  "data": {
    "id": "65f7e8c9d123456789abcdef",
    "name": "John Updated",
    "email": "john@example.com",
    "age": 26,
    "isActive": false,
    ...
  }
}
```

### 5. Delete User
**DELETE** `/api/users/:id`

**Response (200):**
```json
{
  "success": true,
  "message": "User deleted successfully",
  "data": {}
}
```

## ❌ Error Responses

### Validation Error (400)
```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [
    "Name is required",
    "Please provide a valid email"
  ]
}
```

### User Not Found (404)
```json
{
  "success": false,
  "message": "User not found"
}
```

### Duplicate Email (409)
```json
{
  "success": false,
  "message": "User with this email already exists"
}
```

### Server Error (500)
```json
{
  "success": false,
  "message": "Server error while creating user",
  "error": "Error details..."
}
```

## 🧪 Testing with Postman

### Import Collection

Create a new Postman collection with the following requests:

1. **Create User** - POST `http://localhost:5000/api/users`
2. **Get All Users** - GET `http://localhost:5000/api/users`
3. **Get User by ID** - GET `http://localhost:5000/api/users/{userId}`
4. **Update User** - PUT `http://localhost:5000/api/users/{userId}`
5. **Delete User** - DELETE `http://localhost:5000/api/users/{userId}`

### Test Cases to Run

✅ **Create User**
- Valid user data → 201 Created
- Missing required fields → 400 Bad Request
- Invalid email format → 400 Bad Request
- Duplicate email → 409 Conflict

✅ **Get All Users**
- Fetch all users → 200 OK

✅ **Get User by ID**
- Valid ID → 200 OK
- Invalid ID format → 400 Bad Request
- Non-existent ID → 404 Not Found

✅ **Update User**
- Valid update → 200 OK
- Update with duplicate email → 409 Conflict
- Invalid validation → 400 Bad Request

✅ **Delete User**
- Valid ID → 200 OK
- Non-existent ID → 404 Not Found

## 📝 User Schema

| Field | Type | Required | Validation |
|-------|------|----------|------------|
| name | String | Yes | 2-50 characters |
| email | String | Yes | Valid email format, unique |
| age | Number | Yes | 1-150 |
| phone | String | No | Valid phone format |
| address | String | No | Max 200 characters |
| isActive | Boolean | No | Default: true |
| createdAt | Date | Auto | Timestamp |
| updatedAt | Date | Auto | Timestamp |

## 🛠️ Tech Stack

- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - ODM for MongoDB
- **dotenv** - Environment variables
- **cors** - Cross-origin resource sharing

## 📚 HTTP Status Codes Used

- **200** - Success (GET, PUT, DELETE)
- **201** - Created (POST)
- **400** - Bad Request (validation errors)
- **404** - Not Found
- **409** - Conflict (duplicate email)
- **500** - Internal Server Error

## 🔐 Best Practices Implemented

✅ Environment variables for configuration  
✅ Async/await for database operations  
✅ Proper error handling with try-catch  
✅ Input validation with Mongoose schemas  
✅ RESTful API design principles  
✅ Clean code structure and separation of concerns  
✅ Comprehensive API documentation  
✅ Proper HTTP status codes  
✅ Email uniqueness validation  
✅ Timestamps for audit trails  

## 🐛 Troubleshooting

### MongoDB Connection Failed
- Ensure MongoDB is running
- Check connection string in `.env`
- Verify network connectivity for Atlas

### Port Already in Use
- Change PORT in `.env` file
- Kill process using port 5000: `lsof -ti:5000 | xargs kill`

### Module Not Found
- Run `npm install` to install dependencies

## 📞 Support

For issues or questions, please create an issue in the repository.

## 📄 License

ISC

---

**Happy Coding! 🚀**