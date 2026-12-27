pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        IMAGE_NAME = 'virtualtabletop'
        DEPLOYMENT_NAME = 'virtualtabletop'
        CONTAINER_NAME = 'virtualtabletop'
        APP_URL = 'http://192.168.49.2:30082/'
    }

    stages {
        stage('Descargar proyecto') {
            steps {
                checkout scm
                echo 'Proyecto descargado desde GitHub'
            }
        }

        stage('Construir imagen Docker') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                    docker save -o /tmp/${IMAGE_NAME}-${BUILD_NUMBER}.tar ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
                echo 'Imagen Docker construida'
            }
        }

        stage('Transferir imagen a Kubernetes') {
            steps {
                sh '''
                    docker exec -i minikube ctr -n k8s.io images import - < /tmp/${IMAGE_NAME}-${BUILD_NUMBER}.tar
                    rm -f /tmp/${IMAGE_NAME}-${BUILD_NUMBER}.tar
                '''
                echo 'Imagen transferida a Minikube'
            }
        }

        stage('Actualizar despliegue') {
            steps {
                sh '''
                    kubectl set image deployment/${DEPLOYMENT_NAME} ${CONTAINER_NAME}=${IMAGE_NAME}:${BUILD_NUMBER}
                    kubectl rollout status deployment/${DEPLOYMENT_NAME} --timeout=240s
                '''
                echo 'Despliegue actualizado'
            }
        }

        stage('Verificar aplicación') {
            steps {
                sh '''
                    kubectl wait --for=condition=Ready pod -l app=virtualtabletop --timeout=180s
                    kubectl get deployment ${DEPLOYMENT_NAME}
                    kubectl get pods -l app=virtualtabletop
                    kubectl get endpoints virtualtabletop-service

                    for i in $(seq 1 20); do
                        if curl -fsS ${APP_URL} -o /dev/null; then
                            echo "Aplicación accesible correctamente"
                            exit 0
                        fi
                        sleep 3
                    done

                    echo "La aplicación no responde"
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'Completado correctamente'
        }
        failure {
            echo 'Error durante el proceso'
        }
    }
}
