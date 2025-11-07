pipeline {
    agent {
        kubernetes {
            label 'python-hello'
            defaultContainer 'python'
            yaml """
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: python
    image: python:3.9-slim
    command:
    - cat
    tty: true
"""
        }
    }
    stages {
        stage('Hello') {
            steps {
                container('python') {
                    sh 'python --version'
                    sh 'echo "print(\\"Hello from Python in Kubernetes!\\")" > hello.py'
                    sh 'python hello.py'
                }
            }
        }
    }
}
