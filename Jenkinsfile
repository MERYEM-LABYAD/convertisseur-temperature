pipeline {
    agent any

    environment {
        // >>> REMPLACE par ton identifiant Docker Hub <<<
        DOCKERHUB_USER = '7meryem7'
        IMAGE          = "${DOCKERHUB_USER}/convertisseur-temperature"
        CONTAINER      = "test-convertisseur-${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'git log -1 --pretty=format:"Dernier commit : %h - %s (%an)"'
            }
        }

        stage('Installation') {
            steps {
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    pip install --default-timeout=100 --retries 10 -r requirements.txt
                '''
            }
        }

        stage('Tests unitaires') {
            steps {
                sh '''
                    . venv/bin/activate
                    mkdir -p rapports
                    pytest -v --junitxml=rapports/resultats.xml
                '''
            }
            post {
                always {
                    junit 'rapports/resultats.xml'
                }
            }
        }

        stage('Build image') {
            steps {
                sh '''
                    docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .
                '''
            }
        }

        stage('Test de l\'image') {
            steps {
                sh '''
                    docker run -d --name $CONTAINER $IMAGE:$BUILD_NUMBER
                    ok=0
                    for i in $(seq 1 20); do
                        if docker exec $CONTAINER python -c "import urllib.request; urllib.request.urlopen('http://localhost:8501/_stcore/health', timeout=2)"; then
                            echo "Application OK (tentative $i)"
                            ok=1
                            break
                        fi
                        sleep 3
                    done
                    [ "$ok" = "1" ] || { echo "L'application ne répond pas"; docker logs $CONTAINER; exit 1; }
                '''
            }
            post {
                always {
                    sh 'docker rm -f $CONTAINER || true'
                }
            }
        }

        stage('Push Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_TOKEN')]) {
                    sh '''
                        echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
                        docker push $IMAGE:$BUILD_NUMBER
                        docker push $IMAGE:latest
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
