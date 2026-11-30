
pipeline {
    agent any

    tools {
        jdk 'JDK17'
        maven 'Maven3.10.2'
    }

    stages {

        stage('Verify Environment') {
            steps {
                bat 'java -version'
                bat 'mvn -version'
                bat 'appium --version'
                bat 'adb devices'
            }
        }

        stage('Run Appium TestNG Suite') {
            steps {
                bat 'mvn clean test -Dsurefire.suiteXmlFiles=testng.xml'
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true,
                  testResults: 'target/surefire-reports/*.xml'

            archiveArtifacts artifacts: 'target/surefire-reports/**, test-output/**',
                             allowEmptyArchive: true
        }

        success {
            echo 'Appium automation execution completed successfully.'
        }

        failure {
            echo 'Appium automation execution failed. Check the console output.'
        }
    }
}
