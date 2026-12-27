pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        IMAGE_NAME = 'virtualtabletop'
        CONTAINER_NAME = 'virtualtabletop-app'
        APP_PORT = '8272'
    }

    stages {

        stage('Descargar proyecto') {
            steps {
                checkout scm
                echo 'Proyecto descargado'
            }
        }

        stage('Construir imagen Docker') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                    docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:latest
                '''
                echo 'Imagen creada'
            }
        }

        stage('Desplegar aplicación') {
            steps {
                sh '''
                    docker rm -f ${CONTAINER_NAME} || true

                    docker run -d \
                      --name ${CONTAINER_NAME} \
                      --restart unless-stopped \
                      -p ${APP_PORT}:${APP_PORT} \
                      -v vtt-save:/app/save \
                      ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
                echo 'Aplicación desplegada'
            }
        }

        stage('Verificar aplicación') {
            steps {
                sh '''
                    for i in $(seq 1 20); do
                      if docker exec ${CONTAINER_NAME} node -e \
                        "fetch('http://127.0.0.1:8272').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"
                      then
                        echo "Aplicación funcionando"
                        exit 0
                      fi
                      sleep 3
                    done

                    echo "Error al iniciar la aplicación"
                    docker logs ${CONTAINER_NAME}
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'Proceso terminado correctamente'
        }
        failure {
            echo 'El proceso ha fallado'
        }
    }
}
