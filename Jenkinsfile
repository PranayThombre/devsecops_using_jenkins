pipeline {
    agent any

    environment {
        SONAR_HOME = tool "Sonar"
    }

    stages {

        stage("Code") {
            steps {
                git url: "https://github.com/PranayThombre/devsecops_using_jenkins.git",
                    branch: "main"

                echo "Code Cloned Successfully"
            }
        }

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

        stage("SonarQube Quality Gates") {
            steps {
                timeout(time: 1, unit: "MINUTES") {
                    waitForQualityGate abortPipeline: false
                }
            }
        }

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
         stage("Build & Test"){
            steps{
                sh 'docker build -t node-app-devsecops:latest .'
                echo "Code Built Successfully"
            }
        }
        stage("Trivy"){
            steps{
                sh "trivy image node-app-devsecops"
            }
        }
        stage("Deploy"){
            steps{
                sh "docker compose down && docker compose up -d"
                echo "App Deployed Successfully"
            }
        }
    }
}
