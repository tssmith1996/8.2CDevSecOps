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
            mail to: "s223512028@deakin.edu.au",
                subject: "Audit: Successful",
                body: "Audit was successful"
        }
        failure{
            echo "========Audit execution failed========"
            mail to: "s223512028@deakin.edu.au",
                subject: "Audit: Failure",
                body: "Audit was not successful"
        }
      }
    }

  }
}