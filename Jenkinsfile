node {
  stage('SCM') {
    checkout scm
  }
  def scannerHome = tool 'SonarScanner';
  def mvn = tool 'mymaven';
  stage('frontend-nodejs') {
    withSonarQubeEnv() {
            sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=frontend-nodejs -Dsonar.sources=services/frontend"

    }
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar'
  }

  stage('api-gateway-nodejs') {
    
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=api-gateway-nodejs -Dsonar.sources=services/api-gateway"
    }
    waitForQualityGate abortPipeline: true, credentialsId: 'sonar'
  }
 stage('catalog-java') {
   
    withSonarQubeEnv() {
      sh "${mvn}/bin/mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=catalog-java -Dsonar.projectName='catalog-java' -Dsonar.sources=services/catalog-service"
    }
  }

}
 
