# 🔐 DevSecOps CI/CD Pipeline for a Node.js Application Using Jenkins

## 📌 Project Overview

This project demonstrates the implementation of a **DevSecOps CI/CD pipeline using Jenkins** to automate the code checkout, code quality analysis, dependency vulnerability scanning, Docker image building, container security scanning, and application deployment of a Node.js application.

The project integrates security practices into the CI/CD workflow instead of treating security as a separate activity.

The application is a Node.js-based Todo List web application built using Express.js and EJS. Jenkins automates the delivery workflow through a declarative Jenkins pipeline.

The pipeline integrates the following tools:

- **Jenkins** – CI/CD pipeline automation.
- **GitHub** – Source code management.
- **SonarQube** – Static code analysis and code quality checks.
- **OWASP Dependency-Check** – Dependency vulnerability scanning.
- **Docker** – Application containerization.
- **Trivy** – Docker image vulnerability scanning.
- **Docker Compose** – Container deployment.
- **Node.js and npm** – Application runtime and dependency management.
- **Mocha** – Application test execution.

The main objective is to understand how DevSecOps practices can be integrated into an automated software delivery pipeline.

---

## 🎯 Project Objectives

- Implement an automated CI/CD pipeline using Jenkins.
- Integrate GitHub for source code management.
- Perform static code analysis using SonarQube.
- Evaluate code quality through SonarQube Quality Gates.
- Scan application dependencies using OWASP Dependency-Check.
- Build a Docker image for the Node.js application.
- Execute automated tests during the Docker image build.
- Scan Docker images for vulnerabilities using Trivy.
- Deploy the application using Docker Compose.
- Understand how security checks can be integrated into different stages of CI/CD.
- Learn how to troubleshoot pipeline failures and container deployment issues.

---

## 🏗️ Project Architecture

The project follows a DevSecOps pipeline in which code quality and security checks are integrated into the application delivery workflow.

```text
                 Developer
                     |
                     |
                Push Code
                     |
                     v
              GitHub Repository
                     |
                     v
              Jenkins Pipeline
                     |
                     v
               Code Checkout
                     |
                     v
              SonarQube Analysis
                     |
                     v
              Quality Gate Check
                     |
                     v
          OWASP Dependency-Check
                     |
                     v
              Docker Build
                     |
                     v
              Mocha Test Execution
                     |
                     v
                Trivy Scan
                     |
                     v
             Docker Compose
                     |
                     v
             Node.js Container
                     |
                     v
              Running Application
                 Port 8000
```

### 🔄 Architecture Workflow

1. The developer pushes application code to the GitHub repository.
2. Jenkins checks out the source code from GitHub.
3. SonarQube analyzes the source code for code quality issues.
4. Jenkins waits for the SonarQube Quality Gate result.
5. OWASP Dependency-Check scans the project dependencies for known vulnerabilities.
6. Jenkins builds the Docker image using the project's Dockerfile.
7. The Dockerfile installs Node.js dependencies and executes the Mocha test suite.
8. Trivy scans the generated Docker image for vulnerabilities.
9. Docker Compose starts the application container.
10. The Node.js application becomes accessible through the configured port.

---

## 🧰 Tools and Technologies Used

| Technology | Purpose |
|---|---|
| Jenkins | Automates the CI/CD pipeline |
| GitHub | Source code management |
| SonarQube | Static code analysis |
| SonarQube Quality Gate | Evaluates code quality status |
| OWASP Dependency-Check | Identifies vulnerable dependencies |
| Docker | Builds application container images |
| Dockerfile | Defines the application image |
| Trivy | Scans container images for vulnerabilities |
| Docker Compose | Runs the application container |
| Node.js | JavaScript runtime |
| Express.js | Backend web application framework |
| EJS | Dynamic HTML templating |
| Mocha | Test framework |
| Chai | Assertion library |
| Ubuntu/Linux | Environment for running the tools |

---

## 📁 Project Structure

```text
devsecops_using_jenkins/
│
├── views/
│   ├── todo.ejs
│   └── edititem.ejs
│
├── Dockerfile
│
├── Jenkinsfile
│
├── docker-compose.yaml
│
├── app.js
│
├── package.json
│
├── package-lock.json
│
├── sonar-project.properties
│
├── test.js
│
└── README.md
```

### 📂 Important Files Explained

**1. Jenkinsfile**

The Jenkinsfile contains the declarative CI/CD pipeline.

It defines the pipeline stages:

- Code checkout.
- SonarQube analysis.
- SonarQube Quality Gate.
- OWASP Dependency-Check.
- Docker build and test.
- Trivy image scanning.
- Docker Compose deployment.

**2. Dockerfile**

The Dockerfile defines how the Node.js application is containerized.

Its responsibilities include:

- Selecting the Node.js base image.
- Setting the working directory.
- Copying application files.
- Installing npm dependencies.
- Running the test command.
- Exposing port 8000.
- Starting the Node.js application.

**3. docker-compose.yaml**

Defines the application service that runs the Docker image.

It maps port 8000 on the host to port 8000 inside the container.

**4. app.js**

Contains the Express.js application logic.

The application supports:

- Displaying the Todo List.
- Adding Todo items.
- Editing existing items.
- Deleting Todo items.
- Sanitizing user-provided Todo content.

**5. package.json**

Defines application dependencies and npm scripts.

Important scripts include:

```json
{
  "start": "node app.js",
  "test": "mocha --recursive --exit",
  "sonar": "sonar-scanner"
}
```

**6. sonar-project.properties**

Contains the SonarQube project configuration, including project metadata, source directory, and source encoding.

**7. test.js**

Contains Mocha-based automated tests using Node.js assertions.

**8. views/**

Contains the EJS templates used by the Todo application to render the user interface.

---

## 🔐 Understanding the DevSecOps Pipeline

The most important part of this project is the Jenkinsfile.

It integrates security and quality checks into the CI/CD process.

### 1. Code Checkout – GitHub Integration

The first stage retrieves the application source code from GitHub.

The Jenkinsfile uses the Git step to clone the repository:

```groovy
stage("Code") {
    steps {
        git url: "https://github.com/PranayThombre/devsecops_using_jenkins.git",
            branch: "main"

        echo "Code Cloned Successfully"
    }
}
```

**Why is this important?**

- Jenkins automatically retrieves the latest source code when the pipeline runs.
- Developers do not need to manually copy application files to the Jenkins server.
- GitHub acts as the centralized source code repository.

### 2. SonarQube Analysis – Static Code Analysis

SonarQube is used to analyze the source code and identify potential code quality issues.

The Jenkins pipeline invokes the SonarQube scanner:

```groovy
stage("SonarQube Analysis") {
    steps {
        withSonarQubeEnv("Sonar") {
            sh """
            $SONAR_HOME/bin/sonar-scanner \
            -Dsonar.projectName=nodetodo \
            -Dsonar.projectKey=nodetodo
            """
        }
    }
}
```

SonarQube can help identify:

- Bugs.
- Code smells.
- Security-related code issues.
- Maintainability problems.
- Other static analysis findings supported by its analyzers.

**Why is SonarQube used?**

It helps developers identify code quality problems before the application is deployed.

### 3. SonarQube Quality Gate

After source code analysis, Jenkins waits for the SonarQube Quality Gate result.

```groovy
stage("SonarQube Quality Gates") {
    steps {
        timeout(time: 1, unit: "MINUTES") {
            waitForQualityGate abortPipeline: false
        }
    }
}
```

A Quality Gate evaluates whether the analyzed project meets the configured quality conditions.

For example, quality conditions can include:

- Code coverage.
- New bugs.
- New vulnerabilities.
- Code duplication.
- Maintainability ratings.

**Important implementation detail:** The current pipeline uses `abortPipeline: false`. Therefore, a failed Quality Gate does not automatically abort the remaining pipeline stages.

For stronger enforcement, you can change it to:

```groovy
waitForQualityGate abortPipeline: true
```

### 4. OWASP Dependency-Check – Dependency Vulnerability Scanning

The project integrates OWASP Dependency-Check to identify known vulnerabilities in application dependencies.

The Jenkinsfile includes:

```groovy
stage("OWASP") {
    steps {
        dependencyCheck(
            odcInstallation: 'OWASP',
            nvdCredentialsId: 'nvd-api-key',
            additionalArguments: '--scan ./ --format XML --format HTML'
        )

        dependencyCheckPublisher(
            pattern: '**/dependency-check-report.xml'
        )
    }
}
```

**What does OWASP Dependency-Check do?**

- Scans project dependencies.
- Identifies dependencies with known vulnerability information.
- Uses vulnerability intelligence such as the National Vulnerability Database.
- Generates vulnerability reports.

The pipeline generates XML and HTML report formats and publishes the XML report through the Jenkins Dependency-Check publisher.

**Why is it important?**

An application may contain vulnerable third-party libraries even when its own source code appears secure.

Dependency scanning helps identify those risks before deployment.

### 5. Docker Build and Test

The next stage builds a Docker image for the application.

```groovy
stage("Build & Test") {
    steps {
        sh 'docker build -t node-app-devsecops:latest .'

        echo "Code Built Successfully"
    }
}
```

The Dockerfile contains the following instructions:

```dockerfile
FROM node:12.2.0-alpine

WORKDIR /node

COPY . .

RUN npm install

RUN npm run test

EXPOSE 8000

CMD ["node","app.js"]
```

**How does this work?**

1. Docker pulls the configured Node.js base image.
2. Sets `/node` as the working directory.
3. Copies application files into the image.
4. Installs application dependencies.
5. Runs the npm test script.
6. Exposes port 8000.
7. Defines the application startup command.

The `npm run test` command executes the Mocha test suite during image building.

If the test command fails, Docker cannot successfully complete that image build.

**Important:** The existing `test.js` contains basic assertion tests. It demonstrates automated test execution, but it is not yet a comprehensive integration or application security test suite.

### 6. Trivy – Docker Image Vulnerability Scanning

After the Docker image is built, the pipeline scans it using Trivy.

```groovy
stage("Trivy") {
    steps {
        sh "trivy image node-app-devsecops"
    }
}
```

Trivy scans container images for security vulnerabilities.

It can identify:

- Vulnerable operating system packages.
- Vulnerable application dependencies.
- Known CVEs.
- Other supported image security findings.

**Why use Trivy?**

A Docker image contains both the application and its underlying packages. Even if application code is secure, vulnerable packages in the image can introduce security risks.

Trivy helps identify these vulnerabilities before deployment.

**Important implementation detail:** The current command does not specify a severity filter or `--exit-code`. Therefore, findings are reported, but the command is not explicitly configured to fail the pipeline based on vulnerability severity.

### 7. Deploy – Docker Compose

The final stage deploys the application using Docker Compose.

```groovy
stage("Deploy") {
    steps {
        sh "docker compose down && docker compose up -d"

        echo "App Deployed Successfully"
    }
}
```

The command:

- Stops and removes the existing Compose-managed application containers.
- Starts the application again in detached mode.
- Runs the application using the Docker Compose configuration.

The current Compose file defines the web service:

```yaml
version: '3.9'

services:
  web:
    image: node-app-devsecops:latest
    ports:
      - "8000:8000"
```

The application is exposed through port 8000.

Open the application using:

```text
http://<SERVER-PUBLIC-IP>:8000
```

If running locally:

```text
http://localhost:8000
```

Make sure the server firewall or AWS security group permits the required access.

---

## 🔄 Complete Pipeline Stage Summary

| Stage | Tool | Main Responsibility |
|---|---|---|
| Code | GitHub / Jenkins | Checkout source code |
| SonarQube Analysis | SonarQube | Static code analysis |
| SonarQube Quality Gates | SonarQube | Evaluate code quality status |
| OWASP | Dependency-Check | Scan vulnerable dependencies |
| Build & Test | Docker / Mocha | Build image and execute tests |
| Trivy | Trivy | Scan Docker image |
| Deploy | Docker Compose | Run the application container |

---

## ⚙️ Prerequisites and Environment Setup

Before executing this project, prepare the following environment.

### Required Software

- Ubuntu/Linux server or VM.
- Jenkins.
- Java runtime compatible with your Jenkins release.
- Git.
- Docker Engine.
- Docker Compose plugin.
- Node.js and npm (for running the application locally).
- SonarQube Server.
- SonarScanner.
- OWASP Dependency-Check Jenkins integration.
- Trivy.

### Jenkins Plugins and Integrations

Install or configure the relevant Jenkins integrations:

| Plugin / Integration | Purpose |
|---|---|
| Pipeline | Execute Jenkins pipeline |
| Git | Checkout GitHub repository |
| SonarQube Scanner | Integrate SonarQube analysis |
| OWASP Dependency-Check | Run dependency vulnerability scans |
| Docker Pipeline (if needed) | Docker-related pipeline integration |

The pipeline also relies on the Jenkins Docker and Docker Compose commands being available to its execution environment.

### Jenkins Global Configuration

Before running the Jenkinsfile, configure the following:

**1. SonarQube Installation**

Navigate to:

Manage Jenkins → Tools

Configure a SonarQube Scanner installation named:

```text
Sonar
```

Then configure the SonarQube server under:

Manage Jenkins → System → SonarQube Servers

Use the server name:

```text
Sonar
```

Configure the authentication token securely.

**2. OWASP Dependency-Check**

Configure the Dependency-Check installation with the name:

```text
OWASP
```

**3. NVD API Credential**

Create a Jenkins credential with the ID:

```text
nvd-api-key
```

Store the NVD API key securely.

**4. Docker Access**

Make sure the Jenkins execution environment can execute:

```bash
docker --version
docker compose version
```

The Jenkins user or agent must have the required Docker permissions.

**5. Trivy Installation**

Verify that Trivy is available to the Jenkins agent:

```bash
trivy --version
```

**Note:** Jenkins tool names and credential IDs must match the names referenced in the Jenkinsfile.

---

## 🚀 Project Setup and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/PranayThombre/devsecops_using_jenkins.git

cd devsecops_using_jenkins
```

### Step 2: Install Application Dependencies

If you want to run the application locally:

```bash
npm install
```

### Step 3: Run Application Tests

```bash
npm test
```

This executes the Mocha test suite configured in `package.json`.

### Step 4: Run the Application Locally

```bash
npm start
```

Open:

```text
http://localhost:8000/todo
```

### Step 5: Build Docker Image Manually

```bash
docker build -t node-app-devsecops:latest .
```

The Dockerfile executes `npm run test` during the image build.

### Step 6: Verify Docker Image

```bash
docker images
```

### Step 7: Scan Docker Image Using Trivy

```bash
trivy image node-app-devsecops:latest
```

### Step 8: Deploy Using Docker Compose

```bash
docker compose up -d
```

### Step 9: Verify Running Containers

```bash
docker ps
```

### Step 10: Access the Application

```text
http://localhost:8000
```

Open the `/todo` route to access the Todo List.

---

## ⚡ Jenkins Pipeline Execution

### Step 1: Open Jenkins

Access the Jenkins dashboard:

```text
http://<JENKINS-SERVER-IP>:8080
```

### Step 2: Create a Pipeline Job

1. Select **New Item**.
2. Enter a project name.
3. Select **Pipeline**.
4. Click **OK**.

### Step 3: Configure Pipeline

In the pipeline configuration:

1. Select Pipeline script from SCM.
2. Choose Git.
3. Enter the repository URL:

```text
https://github.com/PranayThombre/devsecops_using_jenkins.git
```

4. Select the branch:

```text
main
```

5. Set the script path:

```text
Jenkinsfile
```

6. Save the configuration.

### Step 4: Execute the Pipeline

Click:

```text
Build Now
```

Jenkins will execute the pipeline stages defined in the Jenkinsfile.

### Step 5: Monitor Pipeline Execution

Open the build number and select:

```text
Console Output
```

Review the output of each stage.

### Step 6: Verify Deployment

After successful execution, verify the running container:

```bash
docker ps
```

Open the application:

```text
http://<JENKINS-SERVER-IP>:8000/todo
```

---

## Screenshots

![Screenshot 1](./screenshots/12-application-running02.png)

## 🔍 Testing and Validation

Use these commands to verify the different components.

### Application Testing

```bash
npm test
```

### Docker Image Verification

```bash
docker images
```

### Container Status

```bash
docker ps
```

### Docker Container Logs

```bash
docker logs <CONTAINER-ID>
```

### Docker Compose Status

```bash
docker compose ps
```

### Trivy Vulnerability Scan

```bash
trivy image node-app-devsecops:latest
```

### OWASP Report Verification

Check the Jenkins workspace for:

```text
dependency-check-report.xml
dependency-check-report.html
```

The reports should be available when the scan completes and the workspace retains the generated files.

### SonarQube Verification

Open your configured SonarQube dashboard and check:

- Project analysis.
- Bugs.
- Vulnerabilities.
- Code smells.
- Quality Gate status.

---


⭐ If you find this project useful, consider giving the repository a star!
