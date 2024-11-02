# Configuration Guide

This guide details all configuration options available in the Galaxy Moderation API.

## Configuration Methods

The application supports two configuration methods:

1. Environment Variables (Recommended)
2. Configuration File (Fallback)

## Environment Variables

Create a `.env` file in the root directory with the following variables:

```plaintext
# Server Configuration
PORT=3000                            # Port number for the API server
NODE_ENV=development                 # Environment (development/production)

# Authentication
JWT_SECRET=your_jwt_secret_here      # Secret for signing JWT tokens
SESSION_SECRET=your_session_secret   # Secret for session management
OPENAI_KEY=your_openai_api_key_here # OpenAI API key for moderation

# Database
DATABASE_URI=your_mongodb_uri_here   # MongoDB connection string
```

## Configuration File

If environment variables are not set, the application falls back to `src/config/config.json`:

```json
{
  "port": 3000,
  "oauth": {
    "tokenExpiration": 3600,
    "refreshTokenExpiration": 2592000,
    "allowedScopes": ["read", "write", "admin"]
  },
  "openaiKey": "your_openai_api_key_here",
  "databaseUri": "your_mongodb_uri_here",
  "environment": "development"
}
```

## Configuration Options Explained

### Server Configuration

| Option | Description | Default | Required |
|--------|-------------|---------|----------|
| PORT | Server port number | 3000 | No |
| NODE_ENV | Environment setting | development | No |

### Authentication Configuration

| Option | Description | Default | Required |
|--------|-------------|---------|----------|
| JWT_SECRET | Secret for JWT token signing | None | Yes |
| SESSION_SECRET | Secret for session management | None | Yes |
| OPENAI_KEY | OpenAI API key for moderation | None | Yes |

### OAuth Configuration

| Option | Description | Default | Required |
|--------|-------------|---------|----------|
| tokenExpiration | Token lifetime in seconds | 3600 | No |
| refreshTokenExpiration | Refresh token lifetime in seconds | 2592000 | No |
| allowedScopes | Array of allowed OAuth scopes | ["read", "write", "admin"] | No |

### Database Configuration

| Option | Description | Default | Required |
|--------|-------------|---------|----------|
| DATABASE_URI | MongoDB connection string | None | Yes |

## Environment-Specific Configuration

### Development Environment
```plaintext
NODE_ENV=development
PORT=3000
```
- Detailed error messages
- Debug logging enabled
- CORS allows all origins
- Token expiration extended for testing

### Production Environment
```plaintext
NODE_ENV=production
PORT=80
```
- Limited error information
- Production-level logging
- Strict CORS settings
- Enhanced security measures
- Standard token expiration

## Security Considerations

1. **OAuth Secrets**
   - Use strong, unique secrets for JWT and sessions
   - Never commit secrets to version control
   - Rotate secrets periodically
   - Use secure secret generation methods

2. **Database Security**
   - Use strong MongoDB credentials
   - Enable MongoDB authentication
   - Restrict database access to necessary IPs
   - Implement proper indexes for OAuth collections

3. **Environment Variables**
   - Use `.env` file for local development
   - Use secure secrets management in production
   - Keep `.env` in `.gitignore`
   - Separate secrets for different environments

## Logging Configuration

Logging levels can be configured through environment variables:

```plaintext
LOG_LEVEL=info    # Options: error, warn, info, debug
LOG_FORMAT=json   # Options: json, text
```

## Rate Limiting Configuration

Rate limiting can be configured through environment variables:

```plaintext
RATE_LIMIT_WINDOW=15    # Time window in minutes
RATE_LIMIT_MAX=100      # Maximum requests per window
```

## CORS Configuration

CORS settings can be configured through environment variables:

```plaintext
CORS_ORIGIN=*           # Allowed origins
CORS_METHODS=GET,POST   # Allowed methods
```

## OAuth Client Management

OAuth client credentials can be managed through environment variables:

```plaintext
ADMIN_CLIENT_ID=admin       # Admin client ID for management
ADMIN_CLIENT_SECRET=secret  # Admin client secret
```

## Troubleshooting

### Common Configuration Issues

1. **Database Connection Failures**
   - Check DATABASE_URI format
   - Verify MongoDB credentials
   - Check network connectivity
   - Verify OAuth collections exist

2. **Authentication Failures**
   - Verify JWT_SECRET is set
   - Check token expiration
   - Verify client credentials
   - Check scope permissions

3. **Port Conflicts**
   - Check if PORT is already in use
   - Verify permissions for port binding
   - Use alternative port if needed

## Best Practices

1. Use environment variables in production
2. Keep sensitive data out of version control
3. Implement proper error handling
4. Monitor configuration changes
5. Document all custom configurations
6. Regular security audits
7. Backup configurations securely
8. Rotate secrets periodically
9. Monitor token usage and expiration
10. Implement proper client credential management
