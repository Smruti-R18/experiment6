pipeline {
    agent any
    tools{
        maven 'Maven'
        jdk 'JDK'
    }
    stages{
        stage('Checkout'){
            steps{
            git branch: 'main',
            url: 'https://github.com/Smruti-R18/exp6'
            }
        }
    stage('Build'){
        steps{
            bat 'mvn clean package'
        }
    }
    stage('Test'){
        steps{
            bat 'mvn test'
        }
    }
    }
}
