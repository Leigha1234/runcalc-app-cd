pipeline {
    agent any
    
    parameters {
        // This allows you to choose the version from Repo A to deploy
        string(name: 'IMAGE_TAG', defaultValue: 'latest', description: 'Docker Image Tag to deploy')
    }

    stages {
        stage('Pull Infrastructure Code') {
            steps {
                // Pulls this repo (Repo B)
                git branch: 'main', url: 'https://github.com/Leigha1234/runcalc-app-cd.git'
            }
        }

        stage('Deploy via Ansible') {
            steps {
                // Runs the playbook and passes the version parameter
                sh "ansible-playbook -i inventory.ini deploy.yml --extra-vars 'docker_tag=${params.IMAGE_TAG}'"
            }
        }
        
        stage('Verify') {
            steps {
                sh 'docker ps'
                echo "Successfully deployed version: ${params.IMAGE_TAG}"
            }
        }
    }
}