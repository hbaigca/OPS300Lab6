pipeline {
    agent { label 'kubectl' }
    triggers { pollSCM('H/10 * * * *') }
    stages {
        stage('Apply manifests') {
            steps {
                sh 'microk8s kubectl apply -f webdeployment.yaml -f webservice.yaml'
            }
        }
        stage('Monitor deployment') {
            steps {
                sh 'microk8s kubectl rollout status deployment/webdeployment --timeout=180s'
                sh 'microk8s kubectl get deployment,pods,svc -l app=web -o wide'
            }
        }
    }
}
