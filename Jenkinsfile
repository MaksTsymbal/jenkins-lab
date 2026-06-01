pipeline {
    agent any
 
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/MaksTsymbal/jenkins-lab.gitt',
                    credentialsId: 'git'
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
