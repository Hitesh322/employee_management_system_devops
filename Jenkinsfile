
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        DOCKER_IMAGE = "hit52/employee_management_system:${BUILD_NUMBER}"
        SCANNER_HOME = tool 'SonarScanner'
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate Application') {
            steps {
                sh 'python3 -m py_compile application/app.py'
            }
        }

        stage('SonarQube Scan') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        $SCANNER_HOME/bin/sonar-scanner \
                        -Dsonar.projectName=employee-management-system \
                        -Dsonar.projectKey=employee-management-system \
                        -Dsonar.sources=application
                    '''
                }
            }
        }

        stage('OWASP Dependency Check') {
            steps {
                withCredentials([
                    string(credentialsId: 'NVD_API_KEY_', variable: 'NVD_KEY')
                ]) {
                    dependencyCheck(
                        odcInstallation: 'DependencyCheck',
                        additionalArguments: "--scan ./application --nvdApiKey ${NVD_KEY} --noupdate"
                    )
                }

                dependencyCheckPublisher(
                    pattern: '**/dependency-check-report.xml'
                )
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE .'
            }
        }

        stage('Trivy Scan') {
            steps {
                sh '''
                    trivy image --scanners vuln --timeout 30m \
                    $DOCKER_IMAGE > trivy-report.txt
                '''
            }
        }

        stage('Docker Hub Login & Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub_creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push $DOCKER_IMAGE

                        docker logout
                    '''
                }
            }
        }

        stage('Kubernetes Deployment') {
            steps {
                sh '''
                    kubectl set image deployment/employee-deployment \
                    employee=$DOCKER_IMAGE

                    kubectl rollout status deployment/employee-deployment
                '''
            }
        }
    }
}

