pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git credentialsId: 'github-token',
                git 'https://github.com/supritambig/ansible-jenkins-nginx.git'
            }
        }

        stage('Execute Ansible Playbook') {
            steps {
                sh '''
                ansible-playbook -i /home/ansible/hosts install_nginx.yml
                '''
            }
        }

    }
}
