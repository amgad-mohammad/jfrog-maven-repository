# 📦 JFrog Demo — Build & Deploy Java Spring Boot App Using Maven + JFrog

This demo shows how to **build and deploy** a Java Spring Boot web application using **Maven** as the build automation tool and **JFrog Repository Manager** as the artifact repository.

---

## 🚀 1. Build the Application

Run the following Maven command:

```bash
mvn clean install
```

This command:

- Cleans previous builds  
- Compiles the application  
- Runs unit tests  
- Packages the application into a JAR file  

After the build completes, the generated artifact will be:

```
jfrog-maven-demo-0.0.1-20251204.120426-1.jar
```

---

## 🐳 2. Install JFrog Repository Manager

JFrog was installed locally using **Docker**:

```docker-compose up

docker-compose.yml

version: '3.8'

services:
  postgresql:
    image: postgres:13
    container_name: artifactory-postgres
    environment:
      POSTGRES_DB: artifactory
      POSTGRES_USER: artifactory
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - artifactory_network
    restart: unless-stopped

  artifactory:
    image: releases-docker.jfrog.io/jfrog/artifactory-oss:7.71.5
    container_name: artifactory
    depends_on:
      - postgresql
    ports:
      - "8082:8082"
    environment:
      - JF_SHARED_DATABASE_TYPE=postgresql
      - JF_SHARED_DATABASE_USERNAME=artifactory
      - JF_SHARED_DATABASE_PASSWORD=password
      - JF_SHARED_DATABASE_URL=jdbc:postgresql://postgresql:5432/artifactory
      - JF_SHARED_DATABASE_DRIVER=org.postgresql.Driver
    volumes:
      - artifactory_data:/var/opt/jfrog/artifactory
    networks:
      - artifactory_network
    restart: unless-stopped
    ulimits:
      nproc: 65535
      nofile:
        soft: 32000
        hard: 40000

volumes:
  postgres_data:
  artifactory_data:

networks:
  artifactory_network:
    driver: bridge
 
```

---

## 🗃️ 3. Create a Private JFrog Repository

Inside JFrog:

1. Navigate to **Repositories**
2. Add Repositories
3- Local Repository
   Example name:
   ```
   maven-local
   ```

---

## 🔐 4. Configure Maven Credentials (settings.xml)

Create or edit the file:

```
~/.m2/settings.xml
```

Add JFrog credentials and repository configuration:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
          http://maven.apache.org/xsd/settings-1.0.0.xsd">

    <servers>
        <server>
            <id>central</id>
            <username>admin</username>
            <password>########</password>
        </server>
    </servers>

</settings>

```

---

## 🔗 5. Configure Maven to Upload Artifacts (pom.xml)

Add the following `distributionManagement` section in **pom.xml**:on whether it’s a **snapshot** or a **release** build.

```xml
    <distributionManagement>
        <repository>
            <id>central</id>
            <name>maven-local</name>
            <url>http://localhost:8082/artifactory/maven-local</url>
        </repository>
    </distributionManagement>
```

> **Note:**  
> The `<id>` values (`central`) **must match** the IDs defined in the `<servers>` section of `settings.xml`.

---

## 📤 6. Deploy Artifact to JFrog

Deploy the application to your private JFrog repository using:

```bash
mvn deploy
```

This command uploads your artifact to the correct JFrog repository.

---

