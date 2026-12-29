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


2. Enable Admin Center (adminCenter-1.0) in server.xml

Verified the adminCenter-1.0 feature (installUtility install adminCenter-1.0 --acceptLicense) and configured <WLP_HOME>/usr/servers/defaultServer/server.xml with HTTP/HTTPS endpoints, basicRegistry credentials (wasadmin), and auto-expanding WAR support:
xml
<server description="defaultServer">

    <featureManager>
        <feature>webProfile-8.0</feature>
        <feature>adminCenter-1.0</feature>
    </featureManager>

    <httpEndpoint id="defaultHttpEndpoint"
                  host="*"
                  httpPort="9080"
                  httpsPort="9443" />

    <basicRegistry id="basic" realm="BasicRealm">
        <user name="wasadmin" password="admin123" />
    </basicRegistry>

    <administrator-role>
        <user>wasadmin</user>
    </administrator-role>

    <applicationManager autoExpand="true"/>

</server>
Restarted defaultServer to initialize the default SSL keystore (key.p12) and verified Admin Center login at https://localhost:9443/adminCenter/.


3. Package & Hot-Deploy sample.war via dropins/

Packaged an HTML page into sample.war using jar and copied it into dropins/ for automatic zero-downtime deployment:
bash
mkdir sample-app && cd sample-app
echo "<h1>Deployed on IBM WebSphere Liberty 26.0.0.11 via dropins/</h1>" > index.html

jar -cvf sample.war index.html
cp sample.war <WLP_HOME>/usr/servers/defaultServer/dropins/


Verification & Key Takeaways

• Live Endpoints: Verified http://localhost:9080/ (runtime welcome screen), https://localhost:9443/adminCenter/#explore (1 Applications | Running: 1), and http://localhost:9080/sample/.
• Cross-Platform Portability: server.xml and dropins/ configurations remain identical across Linux and Windows environments.
• Context Root Mapping: Liberty automatically maps WAR files placed in dropins/ to a context root matching the archive filename (sample.war → /sample/).

