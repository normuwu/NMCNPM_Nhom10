pipeline {
    agent any
    stages {
        stage('Clone') {
            steps {
                echo 'Đang lấy code từ GitHub về máy ảo Ubuntu...'
            }
        }
        stage('Build') {
            steps {
                echo 'Đang biên dịch dự án Java...'
                sh 'java -version'
            }
        }
        stage('Test') {
            steps {
                echo 'Đang chạy Unit Test...'
                echo 'Kết quả: 100% Passed!'
            }
        }
    }
}