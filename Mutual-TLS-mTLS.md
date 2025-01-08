### **Mutual TLS (mTLS)**

**Steps**:

1. **Client Initiation**:
    - The Web App sends a `ClientHello` message to the Central Server, initiating mTLS handshake.
2. **Server Response**:
    - The Central Server responds with a server certificate and verification message.
3. **Client Verification**:
    - The Web App verifies the server certificate and sends its own certificate for validation.

**Example JSON for Mutual TLS (mTLS)**:

1. **ClientHello** (From Web App to Central Server):
    
    ```json
    {
        "type": "ClientHello",
        "timestamp": "2025-01-06T12:45:10Z",
        "data": {
            "clientId": "webapp-123",
            "protocolVersion": "1.0"
        }
    }
    ```
    
2. **ServerCertificate** (From Central Server to Web App):
    
    ```json
    {
        "type": "ServerCertificate",
        "timestamp": "2025-01-06T12:45:12Z",
        "data": {
            "serverId": "central-server-1",
            "certificate": "server-certificate-data"
        }
    }
    ```
    
3. **ClientCertificate** (From Web App to Central Server):
    
    ```json
    {
        "type": "ClientCertificate",
        "timestamp": "2025-01-06T12:45:14Z",
        "data": {
            "clientId": "webapp-123",
            "certificate": "client-certificate-data"
        }
    }
    ```
