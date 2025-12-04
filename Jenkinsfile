pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Build') {
            steps { sh 'mvn -q clean compile' }
        }

        stage('Test') {
            steps { sh 'mvn -q test' }
            post {
                always { junit 'target/surefire-reports/*.xml' }
            }
        }

        stage('Package') {
            steps { sh 'mvn -q package' }
        }

        stage('Deploy') {
            steps {
                sh '''
                mkdir -p $WORKSPACE/deployments
                cp target/*.jar $WORKSPACE/deployments/
                '''
            }
        }

        stage('Run Application') {
            steps {
                sh 'nohup java -jar target/*.jar > app.log 2>&1 &'
                echo "App started in background. Check app.log"
            }
        }
    }

    post {
        success { echo "✔ Build, Test & Deploy Successful!" }
        failure { echo "✘ Pipeline Failed!" }
    }
}
