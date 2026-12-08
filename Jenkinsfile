pipeline {
    agent any

    environment {
        EC2_IP = "54.92.204.225"
    }

    stages {

        stage('Clone Backend Repo') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Prasanth10088/abc-backend.git'
            }
        }

        stage('Install & Build') {
            steps {
                sshagent(credentials: ['ssh-privatekey']) {

                    // Step 1: Create directory on EC2
                    sh '''
                    ssh -o StrictHostKeyChecking=no ubuntu@${EC2_IP} \
                    "mkdir -p /home/ubuntu/abc-backend"
                    '''

                    // Step 2: Copy backend repository to EC2
                    sh '''
                    scp -o StrictHostKeyChecking=no -r \
                    ${WORKSPACE}/. \
                    ubuntu@${EC2_IP}:/home/ubuntu/abc-backend/
                    '''

                    // Step 3: Build and run Docker container
                    sh '''
                    ssh -o StrictHostKeyChecking=no ubuntu@${EC2_IP} '
                    set -e

                    cd /home/ubuntu/abc-backend

                    sudo docker stop bkapp || true
                    sudo docker rm bkapp || true
                    sudo docker rmi bkimage || true

                    sudo docker build -t bkimage .

                    sudo docker run -d \
                    --restart unless-stopped \
                    -p 5000:5000 \
                    --name bkapp bkimage

                    sudo docker ps
                    '
                    '''
                }
            }
        }
    }
}
