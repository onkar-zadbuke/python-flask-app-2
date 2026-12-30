pipeline {

agent any
environment{
    DOCKERHUB_CREDENTIALS = credentials('docker-hub')
    DOCKER_IMG_NAME = 'pythonflaskapp'
    DOCKER_IMG_PREFIX = 'onkarzadbuke'
    DOCKER_IMG_TAG = 'v4'
}
stages {
stage('Build docker image') {
steps {
sh 'docker build -t $DOCKER_IMG_PREFIX/$DOCKER_IMG_NAME:$DOCKER_IMG_TAG .'

    }

}
stage('login to dockerhub') {
steps{
sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'

    }

}   

stage('push image'){
steps{
sh 'docker push $DOCKER_IMG_PREFIX/$DOCKER_IMG_NAME:$DOCKER_IMG_TAG'

     }

        }
stage('K8s App Deployment'){
    steps{

        sh 'kubectl -f apply /kubernetes-manifests -- kubeconfig /var/lib/jenkins/.kube/config'
    }
}    

    }

post {

always {

sh 'docker logout'

            }

     }

}

