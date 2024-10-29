# API Documentation

This document provides detailed information about all available endpoints in the Galaxy Moderation API.

## Authentication

All API endpoints require the following headers:
- `x-api-key`: Your API authentication key
- `x-user-id`: The ID of the user making the request

Example:
```bash
curl -H "x-api-key: your_api_key_here" -H "x-user-id: user123" http://localhost:3000/api/messages
```

## API Endpoints

### Message Storage

#### POST /api/messages
Store chat messages without moderation.

**Request Headers:**
```
Content-Type: application/json
x-api-key: your_api_key_here
x-user-id: user123
```

**Request Body:**
```json
{
  "content": "message text",
  "username": "user123",
  "userId": "12345",
  "channelName": "channel",
  "channelId": "67890"
}
```

**Response:**
```json
{
  "message": "Message stored successfully",
  "data": {
    "_id": "message_id",
    "content": "message text",
    "username": "user123",
    "timestamp": "2023-12-20T12:00:00Z",
    "userId": "12345",
    "channelName": "channel",
    "channelId": "67890"
  }
}
```

### Content Moderation

#### POST /api/moderate
Moderate content without storing it.

**Request Headers:**
```
Content-Type: application/json
x-api-key: your_api_key_here
x-user-id: user123
```

**Request Body:**
```json
{
  "content": "content to moderate",
  "channelType": "normal",
  "channelId": "67890"
}
```

**Response:**
```json
{
  "message": "Content moderated successfully",
  "action": "ALLOW",
  "analysis": {
    "categories": {
      "hate": "none",
      "violence": "none",
      "sexual": "none",
      "selfHarm": "none",
      "harassment": "none"
    },
    "highestSeverity": 0.01,
    "flaggedCategory": null
  },
  "severity": 0.01
}
```

### Combined Chat Moderation

#### POST /api/chat-moderation
Store and moderate chat messages in one operation.

**Request Headers:**
```
Content-Type: application/json
x-api-key: your_api_key_here
x-user-id: user123
```

**Request Body:**
```json
{
  "content": "message text",
  "username": "user123",
  "userId": "12345",
  "channelName": "channel",
  "channelId": "67890",
  "channelType": "normal"
}
```

**Response:**
```json
{
  "message": {
    "_id": "message_id",
    "content": "message text",
    "username": "user123",
    "timestamp": "2023-12-20T12:00:00Z",
    "userId": "12345",
    "channelName": "channel",
    "channelId": "67890"
  },
  "moderation": {
    "action": "ALLOW",
    "analysis": {
      "categories": {
        "hate": "none",
        "violence": "none",
        "sexual": "none",
        "selfHarm": "none",
        "harassment": "none"
      },
      "highestSeverity": 0.01,
      "flaggedCategory": null
    },
    "severity": 0.01
  }
}
```

### Message Retrieval

#### GET /api/channels/:channelId/messages
Retrieve messages for a specific channel.

**Request Headers:**
```
x-api-key: your_api_key_here
x-user-id: user123
```

**Query Parameters:**
- `limit` (optional): Number of messages to return (default: 100)
- `skip` (optional): Number of messages to skip (default: 0)
- `startDate` (optional): Filter messages from this date
- `endDate` (optional): Filter messages until this date
- `moderatedOnly` (optional): If true, return only moderated messages

**Response:**
```json
{
  "messages": [
    {
      "_id": "message_id",
      "content": "message text",
      "username": "user123",
      "timestamp": "2023-12-20T12:00:00Z",
      "userId": "12345",
      "channelName": "channel",
      "channelId": "67890"
    }
  ]
}
```

### Training Data

#### GET /api/training-data
Retrieve messages for AI training purposes.

**Request Headers:**
```
x-api-key: your_api_key_here
x-user-id: user123
```

**Query Parameters:**
- `limit` (optional): Number of messages to return (default: 1000)
- `skip` (optional): Number of messages to skip (default: 0)
- `moderatedOnly` (optional): If true, return only moderated messages
- `categories` (optional): Comma-separated list of categories to filter by
- `startDate` (optional): Filter messages from this date
- `endDate` (optional): Filter messages until this date

**Response:**
```json
{
  "data": [
    {
      "_id": "message_id",
      "content": "message text",
      "moderationType": "ALLOW",
      "toxicityScore": 0.01,
      "categories": {
        "hate": "none",
        "violence": "none"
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
  "error": "Bad Request",
  "message": "Invalid request parameters"
}
```

### 401 Unauthorized
```json
{
  "error": "Unauthorized",
  "message": "Invalid API key"
}
```

### 403 Forbidden
```json
{
  "error": "Forbidden",
  "message": "Access denied"
}
```

### 404 Not Found
```json
{
  "error": "Not Found",
  "message": "Resource not found"
}
```

### 500 Internal Server Error
```json
{
  "error": "Internal Server Error",
  "message": "An unexpected error occurred"
}
```

## Rate Limiting

The API implements rate limiting to prevent abuse. The default limits are:
- 100 requests per minute per API key
- 1000 requests per hour per API key

When rate limit is exceeded, the API returns:
```json
{
  "error": "Too Many Requests",
  "message": "Rate limit exceeded"
}
```

## Best Practices

1. Always include required headers
2. Implement proper error handling
3. Use appropriate content types
4. Handle rate limiting gracefully
5. Validate request parameters
6. Monitor API response times
7. Implement retry logic for failures
