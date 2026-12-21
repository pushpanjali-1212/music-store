node {
  stage('SCM') {
    checkout scm
  }

  def scannerHome = tool 'SonarScanner'
  def mvn = tool 'mymaven'

  stage('frontend-nodejs') {
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=frontend-nodejs -Dsonar.sources=services/frontend"
    }
  }
  stage('frontend-qualitygate') {
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar'
  }

  stage('api-gateway-nodejs') {
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=api-gateway-nodejs -Dsonar.sources=services/api-gateway"
    }
  }
  stage('api-gateway-qualitygate') {
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar'
  }

  stage('catalog-java') {
    dir('services/catalog-service') {
      withSonarQubeEnv() {
        sh "${mvn}/bin/mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar -Dsonar.projectKey=catalog-java -Dsonar.projectName='catalog-java'"
      }
    }
  }
  stage('catalog-qualitygate') {
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar'
  }

  stage('inventory-dotnet') {
    dir('services/inventory-service') {
      withSonarQubeEnv() {
        sh 'dotnet tool update dotnet-sonarscanner --tool-path $WORKSPACE/.sonar-tools'
        sh '$WORKSPACE/.sonar-tools/dotnet-sonarscanner begin /k:"inventory-dotnet" /d:sonar.host.url=$SONAR_HOST_URL /d:sonar.token=$SONAR_AUTH_TOKEN'
        sh 'dotnet build'
        sh '$WORKSPACE/.sonar-tools/dotnet-sonarscanner end /d:sonar.token=$SONAR_AUTH_TOKEN'
      }
    }
  }
  stage('inventory-qualitygate') {
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar'
  }

  stage('cart-nodejs') {
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=cart-nodejs -Dsonar.sources=services/cart-service"
    }
  }
  stage('cart-qualitygate') {
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar'
  }

  stage('order-python') {
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=order-python -Dsonar.sources=services/order-service"
    }
  }
  stage('order-qualitygate') {
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar'
  }

  stage('payment-ruby') {
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=payment-ruby -Dsonar.sources=services/payment-service"
    }
  }
  stage('payment-qualitygate') {
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar'
  }

  stage('shipping-python') {
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=shipping-python -Dsonar.sources=services/shipping-service"
    }
  }
  stage('shipping-qualitygate') {
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar'
  }
}
