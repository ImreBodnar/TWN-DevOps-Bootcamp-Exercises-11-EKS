#!/usr/bin/env groovy

pipeline {
    agent any

    tools {
        nodejs "my-nodejs"
    }

    environment {
        NEXUS_ADDRESS = "161.35.197.245:8082"
        APP_NAME = "nodejs-app-for-aws"
        MAIN_BRANCH_NAME = "main"
    }

    stages {
        stage("BuildImage") {
             when {
                branch MAIN_BRANCH_NAME
            }

            steps {
                script {
                    echo "----- BUILDING DOCKER IMAGE -----"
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

                    env.IMAGE_NAME = "${NEXUS_ADDRESS}/${APP_NAME}:${NEW_VERSION}"
                    echo "FULL IMAGE NAME: ${IMAGE_NAME}"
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