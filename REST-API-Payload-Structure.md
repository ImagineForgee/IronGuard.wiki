### **REST API Payload Structure**

1. **POST /server/start** (Request):
    
    ```json
    {
        "serverId": "sub-server-1",
        "parameters": {
            "memoryLimit": "2GB",
            "cpuLimit": "50%"
        }
    }
    ```
    
2. **Response**:
    
    ```json
    {
        "status": "success",
        "message": "Server started successfully.",
        "serverId": "sub-server-1",
        "metrics": {
            "cpuUsage": "45%",
            "memoryUsage": "1.8GB"
        }
    }
    ```
