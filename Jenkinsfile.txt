@Library('belajar-lib') _

pipeline {
    agent any
    stages {
        stage('Hello') {
            steps {
                hello()
            }
        }
    }
}
