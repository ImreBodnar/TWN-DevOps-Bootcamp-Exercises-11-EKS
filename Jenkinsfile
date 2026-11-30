#!/usr/bin/env groovy

pipeline {
    agent any

    tools {
        gradle "my-gradle"
    }

    environment {
        REPO_NAME = "bodnarimredocker"
        APP_NAME = "java-app-e11"
        MAIN_BRANCH_NAME = "main"
        NEW_VERSION = "1.0"
    }

    stages {
        stage("BuildApp") {
            when {
                branch MAIN_BRANCH_NAME
            }

            steps {
                script {
                    echo "----- BUILDING APPLICATION -----"

                    sh "gradle clean build"
                }
            }
        }

        stage("BuildImage") {
             when {
                branch MAIN_BRANCH_NAME
            }

            steps {
                script {
                    echo "----- BUILDING DOCKER IMAGE -----"

                    sh "docker build -t $REPO_NAME/$APP_NAME:$NEW_VERSION ."
                }
            }
        }

        stage("PushImageToRegistry") {
             when {
                branch MAIN_BRANCH_NAME
            }

            steps {
                script {
                    echo "----- PUSHING DOCKER IMAGE TO DOCKERHUB -----"

                    withCredentials([usernamePassword(credentialsId: 'docker-hub-repository', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PWD')]) {
                        sh "echo $DOCKER_PWD | docker login -u $DOCKER_USER --password-stdin"
                        sh "docker push $REPO_NAME/$APP_NAME:$NEW_VERSION"
                    }
                }
            }
        }

        stage("DeployToK8s") {
             when {
                branch MAIN_BRANCH_NAME
            }

            steps {
                script {
                    echo "----- DEPLOYING TO AWS EKS -----"

                    env.FULL_IMAGE_NAME = "${REPO_NAME}/${APP_NAME}:${NEW_VERSION}"
                    echo "FULL IMAGE NAME: ${FULL_IMAGE_NAME}"
                }
            }
        }
    }

    post {
        always {
            echo "END OF PIPELINE EXECUTION."
        }

        success {
            echo "THE PIPELINE FINISHED SUCCESSFULLY!"
        }

        failure {
            echo "SOME ERRORS OCCURED!"
        }
    }
}