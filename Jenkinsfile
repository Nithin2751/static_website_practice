pipeline {
    agent any // Specifies that the Pipeline can run on any available agent.

    stages {
        stage('Build') { // Defines a stage named 'Build'
            steps {
                echo 'Building the application...' // Executes a simple echo command
                // Add your build commands here, e.g., sh 'mvn clean install'
            }
        }

        stage('Test') { // Defines a stage named 'Test'
            steps {
                echo 'Running tests...' // Executes a simple echo command
                // Add your test commands here, e.g., sh 'mvn test'
                // You can also integrate with test reporting tools like JUnit
                // junit '**/target/*.xml'
            }
        }

        stage('Deploy') { // Defines a stage named 'Deploy'
            steps {
                echo 'Deploying the application...' // Executes a simple echo command
                // Add your deployment commands here, e.g., sh 'deploy.sh'
            }
        }
    }

    post { // Defines actions to take after the Pipeline completes
        always {
            echo 'Pipeline finished.'
        }
        success {
            echo 'Pipeline succeeded!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
