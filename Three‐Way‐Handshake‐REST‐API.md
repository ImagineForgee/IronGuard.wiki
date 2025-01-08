### **Three-Way Handshake for REST API**

**Steps**:

1. **Client Initiation**:
    - The Web App sends a `POST /handshake` request to the Central Server.
2. **Server Acknowledgment**:
    - The Central Server responds with a `200 OK` and includes a `sessionId` and `ackCode` in the payload.
3. **Client Confirmation**:
    - The Web App sends a `POST /handshake/confirm` request with the `ackCode` and `sessionId`.

---

**Example JSON for REST Handshake**:

1. **Client Initiation** (Request):
    
    ```json
    {
        "clientId": "webapp-123",
        "protocolVersion": "1.0"
    }
    ```
    
2. **Server Acknowledgment** (Response):
    
    ```json
    {
        "status": "ok",
        "sessionId": "session-5678",
        "ackCode": "ack-3456",
        "serverId": "central-server-1"
    }
    ```
    
3. **Client Confirmation** (Request):
    
    ```json
    {
        "clientId": "webapp-123",
        "sessionId": "session-5678",
        "ackCode": "ack-3456"
    }
    ```
    
4. **Server Final Response**:
    
    ```json
    {
        "status": "confirmed",
        "sessionId": "session-5678",
        "serverId": "central-server-1"
    }
    ```
