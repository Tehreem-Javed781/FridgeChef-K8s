// FridgeChef CD pipeline (Assignment 4): push -> build -> Docker Hub -> K3s
pipeline {
    agent any

    triggers {
        githubPush()
    }

    options {
        disableConcurrentBuilds()
        timeout(time: 9, unit: 'MINUTES')
    }

    environment {
        IMAGE      = 'tehreemtj/fridgechef'
        KUBECONFIG = '/etc/rancher/k3s/k3s.yaml'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    def sha = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.TAG = "${env.BUILD_NUMBER}-${sha}"
                }
                sh 'echo "RESPONSE_DELAY is $(cat RESPONSE_DELAY)"'
            }
        }

        stage('Build image') {
            steps {
                sh 'docker build -t $IMAGE:$TAG .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_TOKEN')]) {
                    sh 'echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin'
                    sh 'docker push $IMAGE:$TAG'
                }
            }
        }

        stage('Roll out on K3s') {
            steps {
                sh 'kubectl set image deployment/web web=$IMAGE:$TAG init-db=$IMAGE:$TAG'
                sh 'kubectl rollout status deployment/web --timeout=180s'
                sh 'kubectl get pods -l app=web -o wide'
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
            sh 'docker image prune -f || true'
        }
    }
}
