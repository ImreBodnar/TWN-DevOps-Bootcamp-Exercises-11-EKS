#!/usr/bin/env groovy

pipeline {
    agent any

    tools {
        gradle "my-gradle"
    }

    environment {
        REPO_NAME = "bodnarimredocker"
        MAIN_BRANCH_NAME = "main"
        APP_NAME = "java-app-e11"
        NEW_VERSION = "1.0"

        AWS_ACCESS_KEY_ID = credentials("aws_access_key")
        AWS_SECRET_ACCESS_KEY = credentials("aws_secret_access_key")
        CLUSTER_NAME = "twn-exercise-11"
        CLUSTER_REGION = "eu-north-1"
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

                    //sh "docker build -t $REPO_NAME/$APP_NAME:$NEW_VERSION ."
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

                    // withCredentials([usernamePassword(credentialsId: 'docker-hub-repository', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PWD')]) {
                    //     sh "echo $DOCKER_PWD | docker login -u $DOCKER_USER --password-stdin"
                    //     sh "docker push $REPO_NAME/$APP_NAME:$NEW_VERSION"
                    // }
                }
            }
        }

        stage("DeployToAwsEks") {
            environment {
                KUBECONFIG = "${WORKSPACE}/.kube/config"
            }
            
            when {
                branch MAIN_BRANCH_NAME
            }

            steps {
                script {
                    echo "----- DEPLOYING APP TO AWS/EKS -----"

                    env.FULL_IMAGE_NAME = "${REPO_NAME}/${APP_NAME}:${NEW_VERSION}"
                    echo "FULL IMAGE NAME: ${FULL_IMAGE_NAME}"

                    sh "aws eks update-kubeconfig --region ${CLUSTER_REGION} --name ${CLUSTER_NAME}"

                    sh "kubectl apply -f kubernetes/app-configmap.yaml -n twn-e11"
                    sh "kubectl apply -f kubernetes/app-secret.yaml -n twn-e11"
                    sh "kubectl apply -f kubernetes/app-deployment.yaml -n twn-e11"
                    sh "kubectl apply -f kubernetes/app-service.yaml -n twn-e11"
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