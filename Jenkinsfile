pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/AFFAAN-7/exhibit_studio-Demo-website.git'
            }
        }

        stage('Deploy Website') {
            steps {
                sh '''
                ssh -i /var/lib/jenkins/keypair.pem \
                -o StrictHostKeyChecking=no \
                ubuntu@52.66.13.129 "mkdir -p /tmp/website"

                scp -i /var/lib/jenkins/keypair.pem \
                -o StrictHostKeyChecking=no \
                -r * \
                ubuntu@52.66.13.129:/tmp/website/

                ssh -i /var/lib/jenkins/keypair.pem \
                -o StrictHostKeyChecking=no \
                ubuntu@52.66.13.129 "
                sudo rm -rf /var/www/html/*
                sudo cp -r /tmp/website/* /var/www/html/
                sudo systemctl reload nginx
                "
                '''
            }
        }
    }
}
