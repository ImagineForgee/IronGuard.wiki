### **Three-Way Handshake with HMAC**

**Steps**:

1. **Client Initiation**:
    - The Web App sends a `HandshakeInit` message to the Central Server with a hash (HMAC).
2. **Server Response**:
    - The Central Server validates the HMAC and responds with a confirmation.
3. **Client Confirmation**:
    - The Web App confirms the handshake with the server using the same HMAC.

**Example JSON for Three-Way Handshake with HMAC**:

1. **HandshakeInit** (From Web App to Central Server):
    
    ```json
    {
        "type": "HandshakeInit",
        "timestamp": "2025-01-06T12:45:30Z",
        "data": {
            "clientId": "webapp-123",
            "hmac": "generated-hmac-hash"
        }
    }
    ```
    
2. **HandshakeAck** (From Central Server to Web App):
    
    ```json
    {
        "type": "HandshakeAck",
        "timestamp": "2025-01-06T12:45:35Z",
        "data": {
            "serverId": "central-server-1",
            "hmac": "generated-hmac-hash"
        }
    }
    ```
    
3. **HandshakeConfirm** (From Web App to Central Server):
    
    ```json
    {
        "type": "HandshakeConfirm",
        "timestamp": "2025-01-06T12:45:40Z",
        "data": {
            "clientId": "webapp-123",
            "hmac": "generated-hmac-hash"
        }
    }
    ```
