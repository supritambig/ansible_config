pipeline {
    agent any

    stages {

        // stage('Clone Repository') {
        //     steps {
        //         git 'https://github.com/your-username/ansible-jenkins-nginx.git'
        //     }
        // }

        stage('Execute Ansible Playbook') {
            steps {
                sh '''
                ansible-playbook -i /home/ansible/hosts install_nginx.yml
                '''
            }
        }

    }
}