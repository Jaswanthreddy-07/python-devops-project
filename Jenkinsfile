pipeline {
    agent any
    stages {
        stage('Install') {
            steps {
                sh 'pip3 install -r requirements.txt'
            }
        }
        stage('Deploy') {
            steps {
                sh 'pkill -f app.py || true'
                sh 'nohup python3 app.py > app.log 2>&1 &'
            }
        }
    }
}
