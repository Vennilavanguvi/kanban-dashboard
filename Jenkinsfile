pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Vennilavanguvi/kanban-dashboard.git'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Server') {
                    sh '''
                        sonar-scanner \
                          -Dsonar.projectKey=Kanban-Dashboard \
                          -Dsonar.projectName=Kanban-Dashboard \
                          -Dsonar.sources=.
                    '''
                }
            }
        }
    }
}
