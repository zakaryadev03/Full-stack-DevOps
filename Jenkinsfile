pipeline {
    agent any
    tools {
        nodejs 'nodejs23'
    }
    environment{
        SCANNER_HOME = tool "sonar-scanner"
    }
    stages {
        stage('Git checkout') {
            steps {
                git branch: 'dev', url: 'https://github.com/zakaryadev03/Full-stack-DevOps.git'
            }
        }
        
        stage('compilation') {
            steps {
                dir('api-gateway'){
                    sh 'find . -name "*.js" -exec node -c {} +'
                }
            }
        }
        
        stage('Backend compilation') {
            steps {
                dir('api-gateway'){
                    sh 'find . -name "*.js" -exec node -c {} +'
                }
            }
        }
        
        stage('Gitleaks scan') {
            steps {
                sh 'gitleaks detect --source ./api-gateway --exit-code 1'
            }
        }

        stage('SonarQube analysis') {
            steps {
                withSonarQubeEnv('sonar') {
                    sh ''' $SCANNER_HOME/bin/sonar-scanner -Dsonar.projectName=NodeJS-Project \
                            -Dsonar.projectKey=NodeJS-Project '''
                }
            }
        }
        
        stage('Quality gate check') {
            steps {
                timeout(time: 1, unit: 'HOURS') {
                    waitForQualityGate abortPipeline: false, credentialsId: 'sonar-token'
                }
            }
        }
        
        stage('Trivy Fs Scan') {
            steps {
                sh 'trivy fs --format table -o fs-report.html .'
            }
        }
        
        stage('Build Docker api-gateway Image') {
            steps {
                script{
                    withDockerRegistry(credentialsId: 'docker-cred') {
                        dir('client'){
                            sh 'docker build -t zakaryab2003/devsecopsapi:latest .'
                            sh 'trivy image --format table -o Frontend-image-report.html zakaryab2003/devsecopsapi:latest'
                            sh 'docker push zakaryab2003/devsecopsapi:latest'
                        }
                    }
                }
            }
        }
    }
}