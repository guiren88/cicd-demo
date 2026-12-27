// Jenkins first Pipeline for cicd-demo — mirrors the Woodpecker greet step.
// Woodpecker .woodpecker.yml (Gitea guiren88/cicd-demo, commit 1d7a85b):
//   steps:
//     - name: greet
//       image: node:20-bookworm
//       commands:
//         - echo hello from woodpecker on k8s
//         - node --version
// Jenkins mirror: same hello + runtime version, on the built-in node.
// The controller image (jenkins/jenkins:lts) has no node/npm/docker, so
// java -version substitutes for node --version. git/uname show the env.
// The Gitea repo is private; no credential was available in this task, so
// this Pipeline script is inline in the Job (not "from SCM").
pipeline {
    agent any
    stages {
        stage('greet') {
            steps {
                echo 'hello from jenkins on k8s'
                sh 'java -version'
                sh 'git --version'
                sh 'uname -a'
            }
        }
    }
}
