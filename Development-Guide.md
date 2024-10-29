# Development Guide

This guide provides information for developers working with the Galaxy Moderation API codebase.

## Project Structure

```
Galaxy/
├── src/
│   ├── config/          # Configuration files
│   ├── controllers/     # Request handlers
│   ├── models/          # Data models
│   ├── repositories/    # Data access layer
│   ├── routes/          # API routes
│   ├── services/        # Business logic
│   └── index.js         # Application entry point
├── tests/               # Test files
├── .env                 # Environment variables
├── .gitignore          # Git ignore file
├── package.json         # Project dependencies
└── README.md           # Project documentation
```

## Development Setup

1. **Clone Repository**
   ```bash
   git clone https://github.com/Xentradi/Galaxy.git
   cd Galaxy
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Start Development Server**
   ```bash
   npm run dev
   ```

## Code Style Guide

### General Guidelines

1. **Naming Conventions**
   - Use camelCase for variables and functions
   - Use PascalCase for classes
   - Use UPPER_CASE for constants

2. **File Naming**
   - Use camelCase for files
   - Add type suffix (e.g., userController.js)
   - Group related files in directories

3. **Code Organization**
   - One class/component per file
   - Related utilities in separate files
   - Clear file/folder structure

### Example Code Structure

```javascript
// Controller Example
class ChatMessageController {
  constructor(messageService) {
    this.messageService = messageService;
  }

  async handleMessage(req, res) {
    try {
      const result = await this.messageService.processMessage(req.body);
      res.json(result);
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }
}

// Service Example
class MessageService {
  constructor(repository) {
    this.repository = repository;
  }

  async processMessage(messageData) {
    // Implementation
  }
}
```

## Testing

### Running Tests

```bash
# Run all tests
npm test

# Run specific test file
npm test -- tests/controllers/messageController.test.js

# Run with coverage
npm run test:coverage
```

### Writing Tests

```javascript
describe('ChatMessageController', () => {
  let controller;
  let mockService;

  beforeEach(() => {
    mockService = {
      processMessage: jest.fn()
    };
    controller = new ChatMessageController(mockService);
  });

  it('should handle message processing', async () => {
    // Test implementation
  });
});
```

## API Development

### Adding New Endpoints

1. **Create Route**
   ```javascript
   // src/routes/newFeature.js
   const express = require('express');
   const router = express.Router();
   const controller = new FeatureController();

   router.post('/', controller.handleRequest);
   
   module.exports = router;
   ```

2. **Create Controller**
   ```javascript
   // src/controllers/featureController.js
   class FeatureController {
     async handleRequest(req, res) {
       try {
         // Implementation
       } catch (error) {
         // Error handling
       }
     }
   }
   ```

3. **Register Route**
   ```javascript
   // src/index.js
   app.use('/api/feature', require('./routes/newFeature'));
   ```

### Error Handling

```javascript
class CustomError extends Error {
  constructor(message, statusCode) {
    super(message);
    this.statusCode = statusCode;
  }
}

// Usage in controllers
try {
  // Implementation
} catch (error) {
  if (error instanceof CustomError) {
    res.status(error.statusCode).json({ error: error.message });
  } else {
    res.status(500).json({ error: 'Internal server error' });
  }
}
```

## Database Operations

### MongoDB with Mongoose

```javascript
// Model Definition
const messageSchema = new mongoose.Schema({
  content: { type: String, required: true },
  userId: { type: String, required: true },
  timestamp: { type: Date, default: Date.now }
});

// Repository Operations
class MessageRepository {
  async create(messageData) {
    return await Message.create(messageData);
  }

  async findById(id) {
    return await Message.findById(id);
  }
}
```

## Debugging

### Debug Configuration

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Debug API",
      "program": "${workspaceFolder}/src/index.js"
