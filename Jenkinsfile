pipeline {
  agent any
  tools {
    nodejs 'node'
    }

  stages {
    stage('Checkout') {
      steps {
        git branch: 'main', url: 'https://github.com/tssmith1996-pmg/8.2CDevSecOps.git'
      }
    }

    stage('Install Dependencies') {
      steps {
        sh 'npm install'
      }
    }

    stage('Run Tests') {
      steps {
        sh 'npm test || true' // Allows pipeline to continue despite test failures
      }
      post {
        success{
            echo "========Tests executed successfully========"
            emailext (
                to: "s223512028@deakin.edu.au",
                subject: "Test ${currentBuild.currentResult}: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "See attached log, or view it at ${env.BUILD_URL}console",
                attachLog: true
            )
        }
        failure{
            echo "========Test execution failed========"
            emailext (
                to: "s223512028@deakin.edu.au",
                subject: "Test ${currentBuild.currentResult}: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "See attached log, or view it at ${env.BUILD_URL}console",
                attachLog: true
            )
        }
      }
    }

    stage('Generate Coverage Report') {
      steps {
        // Ensure coverage report exists
        sh 'npm run coverage || true'
      }
    }

    stage('NPM Audit (Security Scan)') {
      steps {
        sh 'npm audit || true' // This will show known CVEs in the output
      }
      post {
        success{
            echo "========Audit executed successfully========"
            emailext (
                to: "s223512028@deakin.edu.au",
                subject: "Security Scan ${currentBuild.currentResult}: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "See attached log, or view it at ${env.BUILD_URL}console",
                attachLog: true
            )
        }
        failure{
            echo "========Audit execution failed========"
            emailext (
                to: "s223512028@deakin.edu.au",
                subject: "Security Scan ${currentBuild.currentResult}: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "See attached log, or view it at ${env.BUILD_URL}console",
                attachLog: true
            )
        }
      }
    }

  }
}