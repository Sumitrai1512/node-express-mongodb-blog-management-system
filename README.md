# Blog Management System

A comprehensive Blog Management System built with Node.js, Express, and MongoDB featuring robust schema validation, custom middleware, and clean MVC architecture.

## Features

- ✅ Complete CRUD operations for blog posts
- ✅ Advanced schema validation with custom validators
- ✅ Category-based filtering
- ✅ View tracking system
- ✅ Custom logging and error handling middleware
- ✅ Environment-based configuration
- ✅ MVC architecture pattern

## Installation

1. Clone the repository
2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory with your environment variables

4. Make sure MongoDB is running on your system

5. Start the application:
```bash
# Development mode (with auto-restart)
npm run dev

# Production mode
npm start
```

## Schema Validation Rules

### Blog Schema:
- **title**: String, required, 5-100 characters
- **content**: String, required, minimum 20 characters
- **author**: String, required, only letters and spaces allowed
- **category**: Enum (`tech`, `lifestyle`, `education`, `travel`), default: `tech`
- **views**: Number, default: 0, minimum: 0
- **isPublished**: Boolean, default: false
- **publishedAt**: Date, required only when `isPublished` is true
- **createdAt**: Auto-generated timestamp
- **updatedAt**: Auto-generated timestamp

### Custom Validations:
- If `isPublished` is true, `publishedAt` is automatically set
- Author name can only contain letters and spaces
- Views cannot be negative

## Project Structure

```
├── models/
│   └── Blog.js              # Blog schema and model
├── controllers/
│   └── blogController.js    # Business logic for blog operations
├── routes/
│   └── blogRoutes.js        # API route definitions
├── middleware/
│   └── index.js             # Custom middleware (logger, error handler)
├── server.js                # Main server file
├── .env                     # Environment variables
└── package.json             # Dependencies and scripts
```

## Error Handling

The application includes comprehensive error handling for:
- Validation errors with detailed messages
- Invalid ObjectId formats
- Database connection issues
- Duplicate key errors
- 404 for undefined routes

## Development

- Use development mode for auto-restart functionality
- Check server logs for request information and errors
- Ensure MongoDB is running before starting the application

## Technologies Used

- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM for MongoDB
- **dotenv** - Environment variable management
- **nodemon** - Development server with auto-restart

## License

ISC
