# Security Guide

## OAuth 2.0 Authentication

The Galaxy Moderation API uses OAuth 2.0 Client Credentials flow for secure service-to-service authentication. This provides enhanced security over static API keys by implementing token expiration, scope-based access control, and unique credentials per service.

### Setting Up Client Credentials

Each service that needs to interact with the Galaxy Moderation API must obtain its own client credentials.

#### Creating New Client Credentials

```bash
curl -X POST http://localhost:3000/auth/clients \
  -H "Content-Type: application/json" \
  -d '{
    "name": "YourServiceName",
    "scope": ["read", "write"]
  }'
```

The response will include:
- `client_id`: Your unique client identifier
- `client_secret`: Your client secret (only shown once - store securely!)
- `name`: Your service name
- `scope`: Granted access scopes

⚠️ **Important**: Store your client secret securely. It cannot be retrieved if lost.

### Authentication Flow

#### 1. Obtaining Access Tokens

Request an access token using your client credentials:

```bash
curl -X POST http://localhost:3000/auth/oauth/token \
  -H "Content-Type: application/json" \
  -d '{
    "grant_type": "client_credentials",
    "client_id": "YOUR_CLIENT_ID",
    "client_secret": "YOUR_CLIENT_SECRET"
  }'
```

The response includes:
- `access_token`: Use this token for API requests
- `token_type`: Always "Bearer"
- `expires_in`: Token lifetime in seconds (3600 = 1 hour)

#### 2. Making API Requests

All API requests require:
1. Authorization header with the Bearer token
2. User identifier header

Example:
```bash
curl http://localhost:3000/api/your-endpoint \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "x-user-id: user123"
```

### Access Scopes

Available scopes:
- `read`: Read-only access to moderation data
- `write`: Ability to submit content for moderation
- `admin`: Full access including client management

Request only the scopes your service needs.

### Security Features

1. **Token Expiration**
   - Access tokens expire after 1 hour
   - Requires regular token refresh
   - Limits impact of token exposure

2. **Unique Credentials**
   - Each service gets its own credentials
   - Allows fine-grained access control
   - Simplifies credential rotation

3. **Scope-Based Access**
   - Granular permission control
   - Principle of least privilege
   - Prevents unauthorized access

4. **Token Revocation**
   - Immediate client access revocation
   - Useful for compromised credentials
   - No service disruption for others

5. **Secure Storage**
   - Client secrets hashed in database
   - Session management for enhanced security
   - Environment variable configuration

### Environment Configuration

Required environment variables:
```env
JWT_SECRET=your-secure-jwt-secret
SESSION_SECRET=your-secure-session-secret
NODE_ENV=development
PORT=3000
```

### Best Practices

1. **Credential Management**
   - Store client credentials securely
   - Never commit credentials to source control
   - Rotate credentials periodically

2. **Token Handling**
   - Implement token refresh logic
   - Handle token expiration gracefully
   - Use secure storage for tokens

3. **Error Handling**
   - Implement proper error handling
   - Monitor for authentication failures
   - Log security events for auditing

4. **Security Monitoring**
   - Monitor for unusual access patterns
   - Track failed authentication attempts
   - Set up alerts for suspicious activity

### Migrating from API Keys

If you're currently using the old API key authentication:

1. Create new client credentials for your service
2. Update your service to use OAuth authentication
3. Test the new authentication in a staging environment
4. Deploy the changes to production
5. Once confirmed working, remove old API key usage

### Support

For security-related issues or questions:
1. Check the error responses for specific issues
2. Review the logs for detailed error information
3. Contact the system administrator for credential management
