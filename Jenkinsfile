// Windows uses "bat", Linux and macOS use "sh".
def runCommand(String command) {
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
                runCommand 'javac HelloWorld.java'
            }
        }
        stage('Run') {
            steps {
                echo 'Running...'
                runCommand 'java HelloWorld'
            }
        }
    }
}
