# Solutions for Exercises-10-Kubernetes-on-AWS-EKS

## Exercise 1

**At first I installed EKSCTL to my virtual machine (Linux Mint):**

```bash
ARCH=amd64
PLATFORM=$(uname -s)_$ARCH

curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$PLATFORM.tar.gz"
tar -xzf eksctl_$PLATFORM.tar.gz -C /tmp && rm eksctl_$PLATFORM.tar.gz
sudo install -m 0755 /tmp/eksctl /usr/local/bin && rm /tmp/eksctl

eksctl version
```

**Next I created the cluster itself:**

```bash
eksctl create cluster --name=twn-exercise-11 --node-type=t3.small --nodes=3 --nodegroup-name=twn-e11-nodes --region=eu-north-1 --kubeconfig=./kubeconfig.twn-e11.yaml
export KUBECONFIG=/home/imre/kubeconfig.twn-e11.yaml
eksctl create fargateprofile --name twn-e11-fargate --namespace twn-e11 --cluster twn-exercise-11

kubectl get node
eksctl get fargateprofile --cluster twn-exercise-11
```

**The new cluster and the Fargate profile:**

![The new cluster and the fargate profile.](Exercise-1-The-Cluster-and-Fargate-Profile.jpg)

## Exercise 2

**I installed MySql from Helm Chart:**

```bash
cd ~/Repositories/TWN-DevOps-Bootcamp-Exercises-11-EKS/kubernetes

helm install mysql oci://registry-1.docker.io/bitnamicharts/mysql -f mysql-helm-values.yaml

helm list
kubectl get all
```

**I deployed PhpMyAdmin:**

```bash
kubectl apply -f app-configmap.yaml
kubectl apply -f phpmyadmin-deployment.yaml

kubectl get all

kubectl port-forward service/phpmyadmin-service 8081:8081
```

**The port-forwarded PhpMyAdmin page in browser:**

![The port-forwarded PhpMyAdmin page in browser.](Exercise-2-The-PhpMyAdmin-in-Browser.jpg)

## Exercise 3

**At first I created a new namespace for the Fargate profile:**

```bash
kubectl create namespace twn-e11
```

**After that I needed to create a secret for pulling the app's image from my private repository:**

```bash
kubectl create secret docker-registry dockerhub-secret --docker-email=DOCKER_MAIL_ADDRESS --docker-username=bodnarimredocker --docker-password=DOCKER_PASSWORD --docker-server=https://index.docker.io/v1/ -n twn-e11
```

**Lastly I deployed the remaining parts of the application:**

```bash
kubectl apply -f app-configmap.yaml -n twn-e11
kubectl apply -f app-secret.yaml -n twn-e11
kubectl apply -f app-deployment.yaml -n twn-e11
kubectl apply -f app-service.yaml -n twn-e11

kubectl get all -n twn-e11
kubectl get secret,configmap -n twn-e11
```

**All the deployed components:**

![All the deployed components.](Exercise-3-The-Deployed-Parts.jpg)

## Exercise 4

**At first I copied all the files needed for the application (including the Dockerfile) from the previous chapter to create a full CI/CD pipeline.**

**I had to install OpenJDK 17 first.**

```bash
# Connect to my Jenkins server by SSH.
ssh -i ./.ssh/digital_ocean_key root@JENKINS_SERVER

# Enter the Jenkins container.
docker ps
docker exec -u 0 -it CONTAINER_ID bash

# Install OpenJDK-17 to build the app.
apt-get update && apt-get install -y wget gpg apt-transport-https
wget -qO - https://packages.adoptium.net/artifactory/api/gpg/key/public | gpg --dearmor -o /usr/share/keyrings/adoptium.gpg
echo "deb [signed-by=/usr/share/keyrings/adoptium.gpg] https://packages.adoptium.net/artifactory/deb $(. /etc/os-release; echo $VERSION_CODENAME) main" > /etc/apt/sources.list.d/adoptium.list
apt-get update && apt-get install -y temurin-17-jdk

# Install AWS CLI to connect AWS.
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o /tmp/awscliv2.zip
unzip -q /tmp/awscliv2.zip -d /tmp
/tmp/aws/install

# Verify installation.
aws --version

# Install gettext-base, which contains envsubst to replace environment variables k8s manifest files.
apt-get install -y gettext-base
```

> Because I used my Jenkins server which I set up during the bootcamp, KubeCTL is already installed on it.

**Here is the entire Jenkinsfile:**

```groovy
#!/usr/bin/env groovy

pipeline {
    agent any

    tools {
        gradle "my-gradle"
    }

    environment {
        MAIN_BRANCH_NAME = "main"
        REPO_NAME = "bodnarimredocker"
        APP_NAME = "java-app-e11"
        NEW_VERSION = "1.0"
        FULL_IMAGE_NAME = "${REPO_NAME}/${APP_NAME}:${NEW_VERSION}"

        AWS_ACCESS_KEY_ID = credentials("aws_access_key")
        AWS_SECRET_ACCESS_KEY = credentials("aws_secret_access_key")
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

                    sh 'docker build -t $REPO_NAME/$APP_NAME:$NEW_VERSION .'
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
                        sh 'echo $DOCKER_PWD | docker login -u $DOCKER_USER --password-stdin'
                        sh 'docker push $REPO_NAME/$APP_NAME:$NEW_VERSION'
                    }
                }
            }
        }

        stage("DeployToAwsEks") {
            environment {
                CLUSTER_NAME = "twn-exercise-11"
                CLUSTER_REGION = "eu-north-1"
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
                    sh 'kubectl apply -f kubernetes/app-deployment.yaml -n $APP_NAMESPACE'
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
```

## Exercise 5

**At first I created a new ECR repository:**

![The new ecr repository.](Exercise-5-The-New-ECR-Repository.jpg)

**I updated the `REPO_NAME` variable to store the ECR url.**
**I updated the stage where I push the newly built image to the repository, from now on it uses ECR:**

```groovy
stage("PushImageToRegistry") {
    when {
        branch MAIN_BRANCH_NAME
    }

    steps {
        script {
            echo "----- PUSHING DOCKER IMAGE TO AWS/ECR -----"

            sh 'aws ecr get-login-password --region $CLUSTER_REGION | docker login -u AWS --password-stdin $REPO_NAME'
            sh 'docker push $FULL_IMAGE_NAME'
        }
    }
}
```

**In the `DeployToAwsEks` stage I updated the row where I apply the `app-deployment.yaml`.**
**I used envsubst to substitute the image's placeholder in deployment file to an environment variable which contains the full name of the image.**

```groovy
sh 'envsubst < kubernetes/app-deployment.yaml | kubectl -n $APP_NAMESPACE apply -f -'
```

**A fragment of the deployment file:**

```yaml
containers:
    - name: twn-e11-app
      image: ${FULL_IMAGE_NAME}
```

## Exercise 6

**At first I created a new IAM Policy (`TwnAutscalerPolicy`) with the necessary permissions:**

![Thew new iam policy.](Exercise-6-1-The-New-IAM-Policy.jpg)

**Then I created a new Identity Provider:**

![Thew new identity provider.](Exercise-6-2-The-New-Identity-Provider.jpg)

**I created a new role (`TwnEksServiceAccountRole`) which uses the new policy (`TwnAutscalerPolicy`):**

![Thew new role.](Exercise-6-3-The-New-Role.jpg)

**After that I deployed a cluster-autoscaler container into the cluster:**

```bash
kubectl apply -f ./kubernetes/cluster-autoscaler.yaml
```

**At this point I realized that this cluster will not scale down to a single node.**
**The reason is that one node does not have enough capacity to run all the pods.**
**At the beginning I created the NodeGroup with the nodetype t3.small, but it's not enough.**
**So I recreated the NodeGroup with a higher nodetype (t3.medium).**
**For this I used these commands:**

```bash
# Create the new nodegroup.
eksctl create nodegroup --cluster twn-exercise-11 --name ng-twn-e11 --node-type t3.medium --nodes 1 --nodes-min 1 --nodes-max 3

# And delete the old one.
eksctl delete nodegroup --cluster twn-exercise-11 --name twn-e11-nodes
```

**The cluster's final state:**

![The cluster's final state.](Exercise-6-4-The-Final-Clsuter.jpg)
