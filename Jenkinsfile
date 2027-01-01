properties([
    disableConcurrentBuilds()
])

timestamps {
node {
    def branchName = (env.BRANCH_NAME ?: env.GIT_BRANCH ?: 'unknown')
        .replaceFirst(/^origin\//, '')
    def chartPath = 'helm/hello-nginx'
    def releaseName = 'hello-nginx'

    stage('Checkout') {
        checkout scm
        echo "Checked out branch: ${branchName}"
    }

    stage('Helm Lint') {
        sh """
            helm lint ${chartPath} \
              --values ${chartPath}/values-dev.yaml
        """
    }

    stage('Helm Template') {
        sh """
            helm template ${releaseName} ${chartPath} \
              --namespace hello-dev \
              --values ${chartPath}/values-dev.yaml
        """
    }

    if (branchName == 'develop') {
        stage('Deploy DEV') {
            sh """
                helm upgrade --install ${releaseName} ${chartPath} \
                  --namespace hello-dev \
                  --create-namespace \
                  --values ${chartPath}/values-dev.yaml \
                  --atomic \
                  --timeout 5m \
                  --wait
            """
        }
    } else {
        echo "Deployment skipped for branch: ${branchName}"
    }
}
}