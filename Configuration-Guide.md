# Configuration Guide

## Environment Configuration

The system uses environment variables for configuration. Create a `.env` file in the root directory:

```env
# Server Configuration
PORT=3000                           # Port number for the server to listen on
NODE_ENV=development               # Environment mode: development or production

# Security
JWT_SECRET=your_jwt_secret_here    # Secret key for JWT token generation/validation
SESSION_SECRET=your_session_secret  # Secret key for session management

# Database
DATABASE_URI=mongodb://localhost:27017/galaxy    # MongoDB connection string

# OpenAI Configuration
OPENAI_KEY=your_openai_api_key_here             # OpenAI API key for moderation services
```

## Core Configuration

Located in `src/config/config.js`, the configuration defines the behavior of the moderation system:

### OAuth Configuration

```javascript
oauth: {
  tokenExpiration: 3600,            // Token expiration in seconds (1 hour)
  refreshTokenExpiration: 2592000,  // Refresh token expiration (30 days)
  allowedScopes: [
    "read",
    "write",
    "admin"
  ]
}
```

### Moderation Configuration

#### Severity Thresholds

```javascript
thresholds: {
  hate: {
    low: 0.4,
    medium: 0.7,
    high: 0.85
  },
  harassment: {
    low: 0.4,
    medium: 0.7,
    high: 0.85
  },
  sexual: {
    low: 0.5,
    medium: 0.75,
    high: 0.9
  },
  violence: {
    low: 0.5,
    medium: 0.75,
    high: 0.9
  },
  "self-harm": {
    low: 0.3,
    medium: 0.6,
    high: 0.8
  },
  spam: {
    low: 0.6,
    medium: 0.8,
    high: 0.9
  }
}
```

#### Strike System

```javascript
strikes: {
  warn: {
    limit: 3,        // Number of warnings before escalation
    decay: "7d"      // Strike decay period
  },
  mute: {
    limit: 2,        // Number of mutes before escalation
    decay: "30d"     // Strike decay period
  },
  tempBan: {
    limit: 2,        // Number of temp bans before permanent ban
    decay: "90d"     // Strike decay period
  }
}
```

#### Action Durations

```javascript
durations: {
  mute: 24,         // Mute duration in hours
  tempBan: 168      // Temporary ban duration in hours (1 week)
}
```

#### Context Modifiers

These modifiers adjust the severity of content based on context:

```javascript
contextModifiers: {
  sensitiveChannel: 0.2,      // Increase severity in sensitive channels
  repeatOffense: 0.3,         // Increase severity for repeat offenders
  newUser: 0.1,              // Increase severity for new users
  trustedUser: -0.2,         // Decrease severity for trusted users
  highActivityPeriod: 0.15    // Increase severity during high activity
}
```

## Configuration Best Practices

1. **Environment Variables**
   - Keep sensitive information in `.env`
   - Use different configurations for development and production
   - Regularly rotate secrets

2. **Security**
   - Regularly review moderation thresholds
   - Monitor strike system effectiveness
   - Keep OAuth token expirations reasonable

3. **Maintenance**
   - Document configuration changes
   - Test changes in development
   - Monitor impact of threshold adjustments
