

# End-to-End CI/CD Pipeline Using Jenkins and Docker

## Project Overview

This project demonstrates an automated CI/CD pipeline using Jenkins, Docker, Maven, and GitHub. Jenkins monitors the GitHub repository for code changes using Poll SCM and automatically executes the pipeline to build a Docker image and run the Spring Boot application inside a Docker container.

## Technologies Used

- Git and GitHub
- Jenkins
- Maven
- Docker
- Spring Boot

## Project Architecture

GitHub → Jenkins (Poll SCM) → Jenkins Pipeline → Docker Build → Docker Container → Running Application

## Project Structure

```text
springboot-project/
│
├── src/
├── pom.xml
├── Dockerfile
└── Jenkinsfile
```

## Dockerfile

The Dockerfile is used to build and package the Spring Boot application.

```dockerfile
FROM maven
WORKDIR /app
COPY . .
RUN mvn package
RUN mv target/*.jar App.jar
ENTRYPOINT ["java", "-jar", "App.jar"]
EXPOSE 9090
```

## Jenkins Pipeline

The Jenkinsfile automates Docker image creation and container execution.

```groovy
pipeline {
    agent any

    stages {
        stage("Execute Dockerfile") {
            steps {
                sh 'docker build -t springboot-project:v1 .'
            }
        }

        stage("Creating Container") {
            steps {
                sh 'docker run -d -p 9090:9090 springboot-project:v1'
            }
        }
    }

    post {
        success {
            emailext(
                to: 'YOUR_EMAIL',
                subject: 'Spring Boot Project',
                body: 'CI/CD pipeline executed successfully.'
            )
        }
    }
}
```

## Pipeline Execution Steps

1. Push the application source code to GitHub.
2. Configure the GitHub repository in Jenkins.
3. Enable Poll SCM to detect repository changes.
4. Jenkins automatically triggers the pipeline when it detects a new commit.
5. Jenkins executes the Jenkinsfile.
6. Docker builds an image using the Dockerfile.
7. Maven packages the Spring Boot application into a JAR file during the Docker image build.
8. Jenkins runs the Docker container.
9. Email notification is configured after successful pipeline execution.

## Access the Application

After successful container execution, access the application using:

```text
http://localhost:9090
```

## GitHub Repository

[Spring Boot CI/CD Pipeline Project](https://github.com/jeevan148/springboot-project)

