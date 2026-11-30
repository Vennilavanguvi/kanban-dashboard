pipeline {
    agent any

    stages {
        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube-Server') {
                        withEnv(["PATH+SONAR_SCANNER=${scannerHome}/bin"]) {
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
    }
}
