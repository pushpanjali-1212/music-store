node {
  stage('SCM') {
    checkout scm
  }
  def scannerHome = tool 'SonarScanner';
  def mvn = tool 'mymaven';
  stage('SonarQube Analysis') {
    def scannerHome = tool 'SonarScanner';
    withSonarQubeEnv() {
      sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=forntend-nodejs -Dsonar.sources=services/forntend"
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
