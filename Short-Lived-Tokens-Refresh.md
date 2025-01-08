### **Short-Lived Tokens with Refresh Mechanism**

**Steps**:

1. **Client Request**:
    - The Web App sends a `Login` request to the Central Server.
2. **Server Response**:
    - The Central Server responds with a short-lived JWT and a refresh token.
3. **Token Refresh**:
    - The Web App sends the refresh token to the server to obtain a new JWT when the original token expires.

**Example JSON for Short-Lived Tokens with Refresh Mechanism**:

1. **Login Request** (From Web App to Central Server):
    
    ```json
    {
        "type": "LoginRequest",
        "timestamp": "2025-01-06T12:45:50Z",
        "data": {
            "username": "user1",
            "password": "password123"
        }
    }
    ```
    
2. **Login Response** (From Central Server to Web App):
    
    ```json
    {
        "type": "LoginResponse",
        "timestamp": "2025-01-06T12:45:55Z",
        "data": {
            "accessToken": "jwt-access-token",
            "refreshToken": "jwt-refresh-token",
            "expiresIn": 3600
        }
    }
    ```
    
3. **Token Refresh Request** (From Web App to Central Server):
    
    ```json
    {
        "type": "TokenRefreshRequest",
        "timestamp": "2025-01-06T12:46:00Z",
        "data": {
            "refreshToken": "jwt-refresh-token"
        }
    }
    ```
    
4. **Token Refresh Response** (From Central Server to Web App):
    
    ```json
    {
        "type": "TokenRefreshResponse",
        "timestamp": "2025-01-06T12:46:05Z",
        "data": {
            "accessToken": "new-jwt-access-token",
            "expiresIn": 3600
        }
    }
    ```
