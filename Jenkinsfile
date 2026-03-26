pipeline {
    agent any

    environment {
        AZURE_SUBSCRIPTION_ID = 'd437c0b9-e689-4c84-a908-1922af6e47a8'
        AZURE_TENANT_ID       = '92d3e6cf-2402-4abd-8ce6-6a17a7da1a66'
        RESOURCE_GROUP        = 'jenkins-get-started-rg'
        WEBAPP_NAME           = 'jenkins-node-app-yunhang0120'
    }

    stages {
        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Azure Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'AzureServicePrincipal',
                    usernameVariable: 'AZURE_CLIENT_ID',
                    passwordVariable: 'AZURE_CLIENT_SECRET'
                )]) {
                    sh '''
                        az login --service-principal \
                          --username $AZURE_CLIENT_ID \
                          --password $AZURE_CLIENT_SECRET \
                          --tenant $AZURE_TENANT_ID
                    '''
                }
            }
        }

        stage('Deploy to Azure') {
            steps {
                sh '''
                    zip -r app.zip .
                    az webapp deploy \
                      --resource-group $RESOURCE_GROUP \
                      --name $WEBAPP_NAME \
                      --src-path app.zip \
                      --type zip
                '''
            }
        }
    }
}
