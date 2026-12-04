pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo "Task: Compile and package the code into a deployable artefact."
                echo "Tool: Maven (build automation tool)"
            }
        }
        stage('Unit and Integration Tests') {
            steps {
                echo "Task: Run unit tests to check each function works, and integration tests to check components work together."
                echo "Tools: JUnit (unit tests), Selenium / Postman (integration tests)"
            }
        }
        stage('Code Analysis') {
            steps {
                echo "Task: Analyse the code for quality, bugs and code smells against industry standards."
                echo "Tool: SonarQube"
            }
        }
        stage('Security Scan') {
            steps {
                echo "Task: Scan the code and its dependencies for known vulnerabilities."
                echo "Tool: OWASP Dependency-Check / Snyk"
            }
        }
        stage('Deploy to Staging') {
            steps {
                echo "Task: Deploy the application to a staging server."
                echo "Tool: AWS CodeDeploy to an AWS EC2 staging instance"
            }
        }
        stage('Integration Tests on Staging') {
            steps {
                echo "Task: Run integration tests on staging to confirm the app works in a production-like environment."
                echo "Tool: Selenium / Postman (Newman)"
            }
        }
        stage('Deploy to Production') {
            steps {
                echo "Task: Deploy the application to the production server."
                echo "Tool: AWS CodeDeploy to an AWS EC2 production instance"
            }
        }
    }
}