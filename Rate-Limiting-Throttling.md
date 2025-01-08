### **Rate Limiting and Throttling**

**Steps**:

1. **Client Request**:
    - The Web App sends an authentication request to the Central Server.
2. **Server Response**:
    - If the rate limit is exceeded, the server responds with an error message, indicating the rate limit has been reached.
3. **Retry After Delay**:
    - The Web App retries the request after the specified delay.

**Example JSON for Rate Limiting and Throttling**:

1. **Authentication Request** (From Web App to Central Server):
    
    ```json
    {
        "type": "AuthRequest",
        "timestamp": "2025-01-06T12:45:20Z",
        "data": {
            "username": "user1",
            "password": "password123"
        }
    }
    ```
    
2. **Rate Limit Exceeded Response** (From Central Server to Web App):
    
    ```json
    {
        "type": "ErrorResponse",
        "timestamp": "2025-01-06T12:45:25Z",
        "data": {
            "errorCode": "RATE_LIMIT_EXCEEDED",
            "message": "Too many requests. Please try again later.",
            "retryAfter": 60
        }
    }
    ```
