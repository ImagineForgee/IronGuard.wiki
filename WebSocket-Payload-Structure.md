### **WebSocket Payload Structure**

1. **Action Request** (From Web App to Central Server):
    
    ```json
    {
        "type": "action",
        "action": "startServer",
        "timestamp": "2025-01-06T12:34:59Z",
        "data": {
            "serverId": "sub-server-1",
            "parameters": {
                "memoryLimit": "2GB",
                "cpuLimit": "50%"
            }
        }
    }
    ```
    
2. **Action Response** (From Central Server to Web App):
    
    ```json
    {
        "type": "response",
        "action": "startServer",
        "status": "success",
        "timestamp": "2025-01-06T12:35:10Z",
        "data": {
            "serverId": "sub-server-1",
            "message": "Server started successfully.",
            "metrics": {
                "cpuUsage": "45%",
                "memoryUsage": "1.8GB"
            }
        }
    }
    ```
