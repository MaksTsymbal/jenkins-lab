pipeline {
    agent any
 
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'git@github.com:ТВІЙ_ЮЗЕРНЕЙМ/jenkins-lab.git',
                    credentialsId: 'github-deploy'
            }
        }
 
        stage('Build') {
            steps {
                echo 'Building project...'
                sh 'ls -la'
            }
        }
 
        stage('Deploy') {
            steps {
                sshPublisher(
                    publishers: [
                        sshPublisherDesc(
                            configName: 'nginx-server',
                            transfers: [
                                sshTransfer(
                                    sourceFiles: 'index.html',
                                    remoteDirectory: ''
                                )
                            ]
                        )
                    ]
                )
            }
        }
    }
 
    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
