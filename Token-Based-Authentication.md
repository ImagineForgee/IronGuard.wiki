### **Token-Based Authentication**

**Steps**:

1. **Client Request**:
    - The Web App sends a `Login` request with a username and password to the Central Server.
2. **Server Response**:
    - The Central Server validates the credentials and responds with a JWT.

**Example JSON for Token-Based Authentication**:

1. **Login Request** (From Web App to Central Server):
    
    ```json
    {
        "type": "LoginRequest",
        "timestamp": "2025-01-06T12:45:00Z",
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
        "timestamp": "2025-01-06T12:45:05Z",
        "data": {
            "accessToken": "jwt-access-token",
            "refreshToken": "jwt-refresh-token",
            "expiresIn": 3600
        }
    }
    ```
