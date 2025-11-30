pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/gabipastor/ejemplojenkins.git'
            }
        }

        stage('Compilar') {
            steps {
                sh 'mvn -B clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Empaquetar') {
            steps {
                sh 'mvn package'
            }
        }
    }

    post {
        success {
            echo '🎉 Build exitoso!'
        }
        failure {
            echo '💥 Algo falló en la build...'
        }
    }
}
