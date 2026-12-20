pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 15, unit: 'MINUTES')
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Python checks') {
            agent { docker { image 'python:3.9'; reuseNode true } }
            stages {
                stage('Install deps') {
                    steps {
                        sh '''
                            python3 -m venv .venv
                            . .venv/bin/activate
                            pip install -r requirements.txt
                        '''
                    }
                }

                stage('Dependency audit') {
                    steps {
                        sh '''
                            . .venv/bin/activate
                            pip install pip-audit
                            pip-audit -r requirements.txt
                        '''
                    }
                }

                stage('Lint / syntax check') {
                    steps {
                        sh '''
                            . .venv/bin/activate
                            python -m compileall -q core config.py
                        '''
                    }
                }

                stage('Test') {
                    steps {
                        sh '''
                            . .venv/bin/activate
                            if ls tests test_*.py *_test.py >/dev/null 2>&1; then
                                pip install pytest
                                pytest
                            else
                                echo "No tests found, skipping"
                            fi
                        '''
                    }
                }
            }
        }

        stage('Docker build') {
            steps {
                sh '''
                    docker build -t smart-fhir-backend:${BUILD_NUMBER} .
                    docker build -f Dockerfile.cron -t smart-fhir-cron:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Image scan') {
            steps {
                sh '''
                    docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
                    aquasec/trivy:latest image \
                    --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 \
                    smart-fhir-backend:${BUILD_NUMBER}
                '''
            }
        }
    }


    post {
        success { echo 'Pipeline passed' }
        failure { echo 'Pipeline failed, check Console Output' }
        cleanup { cleanWs() }
    }
}