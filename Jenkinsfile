pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git 'https://github.com/nitinredddy/CC_LAB-6'
            }
        }

        stage('Build Backend Image') {
            steps {
                sh 'docker build -t backend-image ./backend'
            }
        }

        stage('Run Backend Container') {
            steps {
                sh '''
                docker rm -f backend-container || true
                docker run -d --name backend-container -p 8081:8081 backend-image
                '''
            }
        }

        stage('Run NGINX Container') {
            steps {
                sh '''
                docker rm -f nginx-container || true
                docker run -d --name nginx-container \
                -p 80:80 \
                --link backend-container \
                -v $(pwd)/nginx/default.conf:/etc/nginx/conf.d/default.conf \
                nginx
                '''
            }
        }
    }
}