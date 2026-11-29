pipeline {
    agent any
    tools {
        maven 'mymaven'
            }
    parameters {
        choice(name: 'ENV', choices: ['Dev', 'Test', 'Prod'], description: 'environment')
    }            
    stages {
            stage('Build for Dev') {
            when {
                expression { params.ENV == 'Dev' }
            }
            steps {
                git 'https://github.com/sonal0409/DevOpsCodeDemo.git'
                sh 'mvn compile'
                sh 'mvn pmd:pmd'
            }
            post {
                success {
                    echo 'Build for Dev is successful'
                    recordIssues sourceCodeRetention: 'LAST_BUILD', tools: [pmdParser(pattern: '**/pmd.xml')]
                }
            }
            }
            stage('Build for Test') {
            when {
                expression { params.ENV == 'Test' }
            }
            steps {
                git 'https://github.com/sundareswaran0101/Jenkins-Pipeline.git'
                sh 'mvn compile'
                sh 'mvn pmd:pmd'
            }
            post {
                success {
                    echo 'Build for Test is successful'
                    recordIssues sourceCodeRetention: 'LAST_BUILD', tools: [pmdParser(pattern: '**/pmd.xml')]
                }
            }
            }
            stage('Build for Prod') {
            when {
                expression { params.ENV == 'Prod' }
            }
            steps {
                git 'https://github.com/sundareswaran0101/Parameter_Jenkins1.git'
                sh 'mvn compile'
                sh 'mvn pmd:pmd'
            }
            post {
                success {
                    echo 'Build for Prod is successful'
                    recordIssues ( sourceCodeRetention: 'LAST_BUILD', tools: [pmdParser(pattern: '**/pmd.xml')])
                    }
                }
            }
        }
    }