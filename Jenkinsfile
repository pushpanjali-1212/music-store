node {
  stage('SCM') {
    checkout scm
  }
  def mvn = tool 'mymaven';
  stage('SonarQube Analysis') {
    def scannerHome = tool 'SonarScanner';
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner"
    }
  }
  waitforQualityGate abortPipeline: true,credentialsId: 'sonar'
}

node {
  stage('SCM') {
    checkout scm
  }
  stage('SonarQube Analysis') {
    def scannerHome = tool 'SonarScanner';
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=api-gateway-nodejs -Dsonar.sources=services/api-gateway"
    }
  }
  waitforQualityGate abortPipeline: true,credentialsId: 'sonar'
  
}

node {
  stage('SCM') {
    checkout scm
  }
  stage('SonarQube Analysis') {
    def scannerHome = tool 'SonarScanner';
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=catalog-nodejs -Dsonar.sources=services/catalog-service"
    
  }
  waitforQualityGate abortPipeline: true,credentialsId: 'sonar'
}
}

node {
  stage('SCM') {
    checkout scm
  }
  stage('SonarQube Analysis') {
    def scannerHome = tool 'SonarScanner for .NET'
    withSonarQubeEnv() {
      sh 'export PATH="$PATH:/var/lib/jenkins/.dotnet/tools" && dotnet sonarscanner begin /k:"shop-inventory-service" /d:sonar.host.url=$SONAR_HOST_URL /d:sonar.token=$SONAR_AUTH_TOKEN'
        sh 'dotnet build'
        sh 'export PATH="$PATH:/var/lib/jenkins/.dotnet/tools" && dotnet sonarscanner end /d:sonar.token=$SONAR_AUTH_TOKEN'
    }
  }
  waitforQualityGate abortPipeline: true,credentialsId: 'sonar'
}
