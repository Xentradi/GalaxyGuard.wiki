# API Documentation

## Authentication

All API endpoints require authentication using JWT tokens:
- `Authorization` header: Bearer token
- `x-user-id` header: User identifier

## Endpoints

### Content Moderation

#### POST /api/moderate
Moderates content using OpenAI's moderation endpoint.

**Request:**
```json
{
  "content": "string",
  "channelType": "normal|sensitive",
  "channelId": "string"
}
```

**Response:**
```json
{
  "message": "Content moderated successfully",
  "action": "ALLOW|WARN|MUTE|TEMP_BAN",
  "analysis": {
    "categories": {
      "hate": "none|low|medium|high",
      "harassment": "none|low|medium|high",
      "self-harm": "none|low|medium|high",
      "sexual": "none|low|medium|high",
      "violence": "none|low|medium|high",
      "spam": "none|low|medium|high"
    },
    "highestSeverity": 0.0,
    "flaggedCategory": "string"
  },
  "severity": 0.0
}
```

### Chat Messages

#### POST /api/messages
Stores a new chat message.

**Request:**
```json
{
  "content": "string",
  "channelId": "string",
  "messageId": "string"
}
```

**Response:**
```json
{
  "message": "Message stored successfully",
  "id": "string"
}
```

#### PATCH /api/messages/:messageId/moderation
Updates the moderation status of a message.

**Request:**
```json
{
  "action": "string",
  "reason": "string"
}
```

**Response:**
```json
{
  "message": "Moderation status updated successfully"
}
```

#### GET /api/channels/:channelId/messages
Retrieves chat messages for a channel.

**Query Parameters:**
- `limit` (optional): Number of messages to return (default: 100)
- `before` (optional): Timestamp to get messages before
- `after` (optional): Timestamp to get messages after

**Response:**
```json
{
  "messages": [
    {
      "id": "string",
      "content": "string",
      "userId": "string",
      "channelId": "string",
      "timestamp": "string",
      "moderationResult": {
        "action": "string",
        "severity": 0.0,
        "categories": {}
      }
    }
  ]
}
```

#### GET /api/training-data
Retrieves moderated messages for training purposes.

**Response:**
```json
{
  "messages": [
    {
      "content": "string",
      "moderationResult": {
        "action": "string",
        "categories": {},
        "severity": 0.0
      }
    }
  ]
}
```

## Error Responses

All endpoints may return the following error responses:

### 400 Bad Request
```json
{
  "message": "Error description"
}
```

### 401 Unauthorized
```json
{
  "message": "Authentication required"
}
```

### 403 Forbidden
```json
{
  "message": "Insufficient permissions"
}
```

### 500 Internal Server Error
```json
{
  "message": "An unexpected error occurred",
  "error": "Detailed error message (development mode only)"
}
