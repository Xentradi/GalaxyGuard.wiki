# Installation Guide

This guide walks you through the process of setting up the Galaxy Moderation API on your system.

## Prerequisites

Before installing the Galaxy Moderation API, ensure you have the following:

- Node.js (Latest LTS version recommended)
- MongoDB installed and running
- Git for version control
- An OpenAI API key
- A secure environment for storing sensitive configuration

## Installation Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/Xentradi/Galaxy.git
   cd Galaxy
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   Create a `.env` file in the root directory with the following structure:
   ```plaintext
   PORT=3000
   API_KEY=your_api_key_here
   OPENAI_KEY=your_openai_api_key_here
   DATABASE_URI=your_mongodb_uri_here
   ```

4. **Database Setup**
   - Ensure MongoDB is running on your system
   - The application will automatically create necessary collections on first run

5. **Verify Installation**
   ```bash
   node index.js
   ```
   The server should start and listen on the configured port (default: 3000)

## Configuration Files

The application uses two main configuration approaches:

1. Environment Variables (Recommended)
   - Use the `.env` file as shown above
   - Environment variables take precedence over config.json

2. Config File (Fallback)
   - Located at `src/config/config.json`
   - Used if environment variables are not set

## Post-Installation Verification

1. **Check Server Status**
   ```bash
   curl http://localhost:3000/health
   ```
   Should return a 200 OK response

2. **Test API Authentication**
   ```bash
   curl -H "x-api-key: your_api_key_here" -H "x-user-id: test_user" \
        http://localhost:3000/api/messages
   ```
   Should return a valid response if authentication is configured correctly

## Common Issues and Solutions

### MongoDB Connection Issues
- Verify MongoDB is running: `mongosh`
- Check DATABASE_URI in .env file
- Ensure network connectivity to MongoDB server

### API Key Issues
- Verify OPENAI_KEY is valid and active
- Check API_KEY matches your configuration
- Ensure all requests include required headers

### Port Conflicts
- If port 3000 is in use, modify PORT in .env file
- Check for other services using the same port

## Next Steps

After successful installation:
1. Review the [Configuration Guide](Configuration-Guide) for detailed settings
2. Check the [API Documentation](API-Documentation) to start using the endpoints
3. Implement proper security measures as described in the [Security Guide](Security-Guide)
