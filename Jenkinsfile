pipeline {
    agent any

    environment {
        IMAGE = "sync-service:test-0.2"
        NAMESPACE = "qa"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/pkpndy/spring-boot-CICD.git'
            }
        }

        stage('Build JAR') {
            steps {
                sh 'cd sync-service && mvn clean package -DskipTests'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'cd sync-service && docker build -t $IMAGE .'
            }
        }

        stage('Load Image into kind') {
            steps {
                sh 'kind load docker-image $IMAGE --name sync-cluster'
            }
        }

        stage('Deploy to K8s') {
            steps {
                sh '''
                kubectl set image deployment/sync-service \
                  sync-service=$IMAGE \
                  -n $NAMESPACE || true

                kubectl rollout status deployment/sync-service -n $NAMESPACE
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                kubectl port-forward svc/sync-service -n qa 8082:80 &
                sleep 5
                curl -f http://localhost:8082/actuator/health
                '''
            }
        }
    }
}