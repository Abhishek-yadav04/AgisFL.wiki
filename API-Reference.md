-----

## **API Reference**

AgisFL Enterprise exposes a comprehensive set of RESTful API endpoints for interacting with the platform.

  * **Base URL**: `http://127.0.0.1:8001`
  * **Authentication**: JWT-based authentication is used in production mode.

### **Core Endpoints**

  * `GET /api/dashboard`: Retrieves comprehensive dashboard data with real-time metrics.
  * `GET /api/health`: Provides a health check and system status.
  * `GET /api/system/metrics`: Returns system performance metrics.

### **Federated Learning Endpoints**

  * `GET /api/fl/strategies`: Lists the available FL strategies.
  * `GET /api/experiments`: Retrieves ML experiments and results.

### **Security & Threats Endpoints**

  * `GET /api/security/metrics`: Returns security performance metrics.
  * `GET /api/threats`: Provides real-time security threats and alerts.

For a complete list of API endpoints and their specifications, please see the [API\_REFERENCE.md](https://www.google.com/search?q=backend/api/API_REFERENCE.md) document. Interactive documentation is also available at `http://127.0.0.1:8001/docs` when the application is running.

-----

