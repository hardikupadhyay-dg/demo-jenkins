pipeline {
    agent any

    parameters {
        string(name: 'USERNAME', defaultValue: 'guest', description: 'Enter your username')
        choice(name: 'ENVIRONMENT', choices: ['dev', 'qa', 'prod'], description: 'Select target environment')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Should we run tests?')
    }

    environment {
        GREETING = "Hello"
        DEPLOY_DIR = "C:\\deployments"   
    }

    stages {

        stage('Checkout Code') {
            steps {
                echo "Checking out code..."
                // Example (if Git is configured)
                // git url: 'https://github.com/hardikupadhyay-dg/demo-jenkins.git', branch: 'main'
            }
        }

        stage('Build') {
            steps {
                echo "${GREETING}, ${params.USERNAME}! Building project for ${params.ENVIRONMENT} environment..."
                bat 'echo Building project...'  
            }
        }

        stage('Run Tests') {
            when {
                expression { return params.RUN_TESTS }  // only run if RUN_TESTS = true
            }
            steps {
                echo "Running tests..."
                bat 'echo Running unit tests...'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying to ${params.ENVIRONMENT}..."
                bat "echo Deploying files to %DEPLOY_DIR%\\${params.ENVIRONMENT}"
            }
        }
    }

    post {
        always {
            echo 'This will always run (cleanup, notifications, etc.)'
        }
        success {
            echo 'Pipeline succeeded'
        }
        failure {
            echo 'Pipeline failed'
        }
        unstable {
            echo 'Pipeline is unstable'
        }
    }
}
