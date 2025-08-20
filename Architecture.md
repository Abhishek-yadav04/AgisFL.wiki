
## **Architecture**

The AgisFL Enterprise platform is built on a robust, multi-tiered architecture designed for scalability, security, and real-time performance.

### **System Architecture Diagram**

```
┌─────────────────────────────────────────────────────────────────┐
│                    AgisFL Enterprise Platform                   │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   Frontend      │   Backend       │   FL Clients                │
│   (React +      │   (FastAPI)     │   (Distributed)             │
│    Electron)    │                 │                             │
└─────────────────┴─────────────────┴─────────────────────────────┘
         │                 │                         │
         │                 │                         │
         ▼                 ▼                         ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────────┐
│   WebSocket     │ │   FL Engine     │ │   Local Models      │
│   Real-time     │ │   Core          │ │   Training          │
└─────────────────┘ └─────────────────┘ └─────────────────────┘
```

### **Component Breakdown**

  * **Frontend Layer**: A modern, responsive user interface built with React, TypeScript, and Vite. The desktop application is powered by Electron.
  * **Backend Layer**: A high-performance backend developed with FastAPI (Python), providing a robust API for the frontend and FL clients. It supports SQLite for development and PostgreSQL for production environments.
  * **Federated Learning Engine**: The core of the platform, implementing FL algorithms and privacy-preserving mechanisms.

### **Data Flow**

  * **FL Training Flow**: Client Data → Local Training → Model Updates → Secure Aggregation → Global Model → Distribution.
  * **Security Monitoring Flow**: Network Traffic → Packet Analysis → Threat Detection → Alert Generation → Response Actions → Logging.
  * **Real-time Updates Flow**: Backend Events → WebSocket → Frontend Updates → UI Refresh → User Notifications.

For a more detailed exploration of the architecture, please refer to the [[ARCHITECTURE.md](https://www.google.com/search?q=ARCHITECTURE.md)](https://www.google.com/search?q=ARCHITECTURE.md) document.

-----

## **Getting Started**

This guide provides instructions for setting up and running AgisFL Enterprise.

### **Prerequisites**

  * Python 3.10+
  * Node.js 16+
  * PostgreSQL (optional, for production)

### **Universal Startup Script (Recommended)**

The easiest way to get started is to use the universal startup script:

```bash
# Run the universal startup script
START_AGISFL.bat

# Choose from available modes:
# 1. Quick Start (Core features, fastest startup)
# 2. Production Mode (Full enterprise features)
# 3. Development Mode (Hot reload enabled)
# 4. Test Mode (Run comprehensive tests)
# 5. Desktop Application (Pure desktop app with Electron)
```

### **Manual Setup**

For a manual setup, please refer to the detailed instructions in the [README.md](README.md) file.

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
