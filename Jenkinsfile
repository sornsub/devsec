pipeline {
  agent any
  tools { 
        maven 'MAVEN3'  
  }
  stages{
    stage('SonarQube Analysis') {
      steps {	
		    withSonarQubeEnv('sonar-devsecops') { 
          sh 'mvn clean verify sonar:sonar -Dsonar.projectKey=devsecops'   
        }
		  }
    } 
  }
}
