# Galaxy Moderation API Wiki

Welcome to the Galaxy Moderation API documentation! This wiki provides comprehensive information about the Galaxy Moderation API, a powerful content moderation system designed for platforms like Twitch and Discord.

## Quick Navigation

- [Installation Guide](Installation-Guide)
- [Configuration Guide](Configuration-Guide)
- [API Documentation](API-Documentation)
- [Architecture Overview](Architecture-Overview)
- [Security Guide](Security-Guide)
- [Development Guide](Development-Guide)

## Project Overview

The Galaxy Moderation API is a robust content moderation system that leverages OpenAI's moderation endpoint to provide intelligent content filtering and moderation suggestions for chat platforms. The API is built with Node.js and follows SOLID principles, offering a scalable and maintainable solution for content moderation needs.

### Key Features

- Real-time content moderation using OpenAI's moderation endpoint
- Message storage and retrieval capabilities
- Flexible API endpoints for various moderation needs
- Secure OAuth 2.0 authentication with client credentials flow
- Scope-based access control
- Comprehensive message history tracking
- Training data collection for AI improvement
- Channel-specific moderation settings

### System Requirements

- Node.js
- MongoDB database
- OpenAI API key
- Secure environment for credential storage

### Getting Started

1. Check the [Installation Guide](Installation-Guide) for setup instructions
2. Follow the [Configuration Guide](Configuration-Guide) to configure your environment
3. Review the [API Documentation](API-Documentation) to understand available endpoints
4. Set up OAuth authentication as described in the [Security Guide](Security-Guide)

### Authentication

The API uses OAuth 2.0 Client Credentials flow for secure service-to-service authentication:
- Each service gets unique client credentials
- Access tokens expire after 1 hour
- Scope-based access control (`read`, `write`, `admin`)
- Token revocation support
- Secure credential storage

For detailed authentication setup and usage:
1. Review the [Security Guide](Security-Guide) for OAuth implementation details
2. Check the [API Documentation](API-Documentation) for authentication endpoints
3. Follow the [Configuration Guide](Configuration-Guide) for required environment setup

### Support and Contribution

The Galaxy Moderation API is licensed under the ISC License. For support or contributions, please refer to the project's GitHub repository.
