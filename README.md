# IBM WebSphere Liberty 26.0.0.11 Setup, Admin Center & WAR Hot-Deployment

This repository documents the installation, JVM configuration, **Admin Center (`adminCenter-1.0`)** setup, and zero-downtime **`.war` hot-deployment** on **IBM WebSphere Liberty 26.0.0.11 (Web Profile 8 + IBM Java SE 8)**—applicable across both **Linux and Windows** environments.

---

## Architecture Overview

![IBM WebSphere Liberty 26.0.0.11 Runtime & Deployment Architecture](images/websphere-liberty-architecture.png)

---

## Environment & Configuration Summary

| Component | Configuration & Path Details |
| :--- | :--- |
| **Application Server** | IBM WebSphere Liberty `26.0.0.11` (Web Profile 8, Built on Open Liberty) |
| **Java Runtime (`JAVA_HOME`)** | IBM SDK, Java Technology Edition 8 (`<WLP_HOME>/java/java`) |
| **Server Instance** | `defaultServer` (`<WLP_HOME>/usr/servers/defaultServer`) |
| **Server Configuration** | `<WLP_HOME>/usr/servers/defaultServer/server.xml` |
| **Hot-Deploy Directory** | `<WLP_HOME>/usr/servers/defaultServer/dropins/` |
| **Active Endpoints** | Welcome Page: `http://localhost:9080/` <br> Admin Center GUI: `https://localhost:9443/adminCenter/` <br> Deployed WAR App: `http://localhost:9080/sample/` |

---

## Step-by-Step Execution

### 1. Configure `JAVA_HOME` & Start `defaultServer`
Pointed `JAVA_HOME` to the bundled IBM Java SE 8 runtime and provisioned `defaultServer`:

```bash
# Linux
export JAVA_HOME=/opt/IBM/wlp/java/java
/opt/IBM/wlp/bin/server create defaultServer
/opt/IBM/wlp/bin/server start defaultServer

# Windows
set JAVA_HOME=C:\IBM\wlp\java\java
C:\IBM\wlp\bin\server.bat create defaultServer
C:\IBM\wlp\bin\server.bat start defaultServer
