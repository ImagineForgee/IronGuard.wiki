### **Three-Way Handshake for WebSockets**

**Steps**:

1. **Initiation**:
    - The Web App sends a `HandshakeInit` message to the Central Server.
2. **Acknowledgment**:
    - The Central Server responds with `HandshakeAck`.
3. **Confirmation**:
    - The Web App sends `HandshakeConfirm` to finalize the connection.

---

**Example JSON for WebSocket Handshake**:

1. **HandshakeInit** (From Web App to Central Server):
    
    ```json
    {
        "type": "HandshakeInit",
        "timestamp": "2025-01-06T12:34:56Z",
        "data": {
            "clientId": "webapp-123",
            "protocolVersion": "1.0",
            "sessionToken": "abcd1234"
        }
    }
    ```
    
2. **HandshakeAck** (From Central Server to Web App):
    
    ```json
    {
        "type": "HandshakeAck",
        "timestamp": "2025-01-06T12:34:57Z",
        "data": {
            "serverId": "central-server-1",
            "protocolVersion": "1.0",
            "sessionToken": "abcd1234"
        }
    }
    ```
    
3. **HandshakeConfirm** (From Web App to Central Server):
    
    ```json
    {
        "type": "HandshakeConfirm",
        "timestamp": "2025-01-06T12:34:58Z",
        "data": {
            "clientId": "webapp-123",
            "confirmationCode": "xyz789"
        }
    }
    ```
