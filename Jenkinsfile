pipeline {
    agent any
    tools { maven 'maven' }
    options { disableConcurrentBuilds() }
    triggers { githubPush() }
    environment {
        MAVEN_OPTS = '-Xmx384m'
        SONAR_SCANNER_JAVA_OPTS = '-Xmx384m'
    }
    stages {
        stage('Cloner le dépôt') {
            steps {
                echo 'Clonage du dépôt GitHub...'
                git branch: 'main', url: 'https://github.com/hamza-rafik/TP32-CICD-Microservices-Jenkins-GitHub-SonarQube-Docker-Compose-Ngrok.git'
            }
        }
        stage('Build and SonarQube Analysis') {
            parallel {
                stage('Car Service') {
                    stages {
                        stage('Build Car Service') {
                            steps {
                                dir('car') {
                                    echo 'Compilation et génération du service Car...'
                                    bat 'mvn clean install -DskipTests'
                                }
                            }
                        }
                        stage('SonarQube Analysis Car Service') {
                            steps {
                                dir('car') {
                                    script {
                                        def mvn = tool 'maven'
                                        withSonarQubeEnv('SonarQube-Car') {
                                            bat """@echo off
set "SONAR_TOKEN=%SONAR_AUTH_TOKEN%"
set "SONAR_USER_HOME=%WORKSPACE%\\.sonar-cache\\car"
"${mvn}\\bin\\mvn.cmd" clean verify sonar:sonar -Dsonar.projectKey=car -Dsonar.projectName=car -DskipTests
"""
                                        }
                                    }
                                }
                            }
                        }
                    }
                }
                stage('Client Service') {
                    stages {
                        stage('Build Client Service') {
                            steps {
                                dir('client') {
                                    echo 'Compilation et génération du service Client...'
                                    bat 'mvn clean install -DskipTests'
                                }
                            }
                        }
                        stage('SonarQube Analysis Client Service') {
                            steps {
                                dir('client') {
                                    script {
                                        def mvn = tool 'maven'
                                        withSonarQubeEnv('SonarQube-Client') {
                                            bat """@echo off
set "SONAR_TOKEN=%SONAR_AUTH_TOKEN%"
set "SONAR_USER_HOME=%WORKSPACE%\\.sonar-cache\\client"
"${mvn}\\bin\\mvn.cmd" clean verify sonar:sonar -Dsonar.projectKey=client -Dsonar.projectName=client -DskipTests
"""
                                        }
                                    }
                                }
                            }
                        }
                    }
                }
                stage('Gateway Service') {
                    steps {
                        dir('gateway') {
                            echo 'Compilation et génération du service Gateway...'
                            bat 'mvn clean install -DskipTests'
                        }
                    }
                }
                stage('Eureka Server') {
                    steps {
                        dir('server_eureka') {
                            echo 'Compilation et génération du serveur Eureka...'
                            bat 'mvn clean install -DskipTests'
                        }
                    }
                }
            }
        }
        stage('Docker Compose') {
            steps {
                dir('deploy') {
                    echo 'Création et déploiement des conteneurs Docker...'
                    withCredentials([file(credentialsId: 'tp32-deploy-env', variable: 'DEPLOY_ENV')]) {
                        bat '@copy /Y "%DEPLOY_ENV%" .env >nul'
                        bat 'docker compose -p tp32 up -d --build'
                    }
                }
            }
        }
    }
}

