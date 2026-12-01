pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    environment {
        PYTHON = '/Library/Frameworks/Python.framework/Versions/3.15/bin/python3'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mkdir -p dist'
                sh '$PYTHON -m zipapp app -o dist/calculator.pyz'
            }
        }

        stage('Test') {
            steps {
                sh '$PYTHON -m unittest -v test_calculator.py'
                sh '$PYTHON dist/calculator.pyz'
            }
        }

        stage('Deploy') {
            steps {
                sh 'mkdir -p "$HOME/cargo"'
                sh 'cp dist/calculator.pyz "$HOME/cargo/"'
            }
        }
    }
}