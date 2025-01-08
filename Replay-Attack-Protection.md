### **Replay Attack Protection**

**Steps**:

1. **Client Request**:
    - The Web App sends a request with a unique identifier (nonce) to the Central Server.
2. **Server Validation**:
    - The Central Server checks if the nonce has been used before.
3. **Server Response**:
    - If the nonce is unique, the request is processed; otherwise, an error is returned.

**Example JSON for Replay Attack Protection**:

1. **Request with Nonce** (From Web App to Central Server):
    
    ```json
    {
        "type": "ActionRequest",
        "timestamp": "2025-01-06T12:46:15Z",
        "data": {
            "clientId": "webapp-123",
            "nonce": "unique-nonce-123456",
            "action": "startServer",
            "parameters": {
                "memoryLimit": "2GB",
                "cpuLimit": "50%"
            }
        }
    }
    ```
    
2. **Error Response** (If Nonce Already Used):
    
    ```json
    {
        "type": "ErrorResponse",
        "timestamp": "2025-01-06T12:46:20Z",
        "data": {
            "errorCode": "REPLAY_ATTACK_DETECTED",
            "message": "Nonce has already been used."
        }
    }
    ```
