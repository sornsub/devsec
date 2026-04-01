pipeline {
  agent any
  tools { 
        maven 'Maven_3_5_2'  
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
