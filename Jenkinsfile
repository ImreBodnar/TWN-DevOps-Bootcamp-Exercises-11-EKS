#!/usr/bin/env groovy

pipeline {
    agent any

    tools {
        gradle "my-gradle"
    }

    environment {
        MAIN_BRANCH_NAME = "main"
        REPO_NAME = "756375699647.dkr.ecr.eu-north-1.amazonaws.com"
        APP_NAME = "twn-e11-java-app"
        NEW_VERSION = "1.0"
        FULL_IMAGE_NAME = "${REPO_NAME}/${APP_NAME}:${NEW_VERSION}"

        AWS_ACCESS_KEY_ID = credentials("aws_access_key")
        AWS_SECRET_ACCESS_KEY = credentials("aws_secret_access_key")

        CLUSTER_REGION = "eu-north-1"
    }

    stages {
        stage("BuildApp") {
            when {
                branch MAIN_BRANCH_NAME
            }

            steps {
                script {
                    echo "----- BUILDING APP -----"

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

                    sh 'docker build -t $FULL_IMAGE_NAME .'
                }
            }
        }

        stage("PushImageToRegistry") {
            when {
                branch MAIN_BRANCH_NAME
            }

            steps {
                script {
                    echo "----- PUSHING DOCKER IMAGE TO AWS-ECR -----"

                    // withCredentials([usernamePassword(credentialsId: 'aws-ecr-repository', usernameVariable: 'USER_VALUE', passwordVariable: 'PWD_VALUE')]) {
                    //     sh 'echo $PWD_VALUE | docker login -u $USER_VALUE --password-stdin $REPO_NAME'
                    //     sh 'docker push $FULL_IMAGE_NAME'
                    // }
                    sh 'aws ecr get-login-password --region $CLUSTER_REGION | docker login -u AWS --password-stdin $REPO_NAME'
                    sh 'docker push $FULL_IMAGE_NAME'
                }
            }
        }

        stage("DeployToAwsEks") {
            environment {
                CLUSTER_NAME = "twn-exercise-11"
                APP_NAMESPACE = "twn-e11"
                KUBECONFIG = "${WORKSPACE}/.kube/config"
            }
            
            when {
                branch MAIN_BRANCH_NAME
            }

            steps {
                script {
                    echo "----- DEPLOYING APP TO AWS/EKS -----"

                    echo "FULL IMAGE NAME: ${FULL_IMAGE_NAME}"

                    sh 'aws eks update-kubeconfig --region $CLUSTER_REGION --name $CLUSTER_NAME'

                    sh 'kubectl apply -f kubernetes/app-configmap.yaml -n $APP_NAMESPACE'
                    sh 'kubectl apply -f kubernetes/app-secret.yaml -n $APP_NAMESPACE'
                    sh 'envsubst < kubernetes/app-deployment.yaml | kubectl -n $APP_NAMESPACE apply -f -'
                    sh 'kubectl apply -f kubernetes/app-service.yaml -n $APP_NAMESPACE'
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