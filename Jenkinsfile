pipeline {
    agent any
    stages {
        stage('Build') { steps { echo 'Build with Maven' } }
        stage('Unit & Integration Tests') { steps { echo 'Run JUnit tests' } }
        stage('Code Analysis') { steps { echo 'Run SonarQube or PMD' } }
        stage('Security Scan') { steps { echo 'Run Snyk scan' } }
        stage('Deploy to Staging') { steps { echo 'Deploy to Staging Server' } }
        stage('Integration Tests on Staging') { steps { echo 'Run Selenium tests' } }
        stage('Deploy to Production') { steps { echo 'Deploy to Production Server' } }
    }
}
