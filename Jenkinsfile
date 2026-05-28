pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'git@github.com:Dhritish-Mukherjee/myapp.git',
                credentialsId: 'github-ssh'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t myapp .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run --name mycontainer myapp'
            }
        }

        stage('Test') {
            steps {
                sh 'docker ps -a'
            }
        }
    }
}
