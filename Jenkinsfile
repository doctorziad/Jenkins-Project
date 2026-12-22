// Windows uses "bat", Linux and macOS use "sh".
def run(String command) {
    if (isUnix()) {
        sh command
    } else {
        bat command
    }
}

pipeline {
    agent any
    triggers {
        githubPush()
    }
    stages {
        stage('Compile') {
            steps {
                echo 'Compiling...'
                run 'javac HelloWorld.java'
            }
        }
        stage('Run') {
            steps {
                echo 'Running...'
                run 'java HelloWorld'
            }
        }
    }
}
