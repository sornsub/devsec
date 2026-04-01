pipeline {
  agent any
  tools { 
        maven 'Maven_3_5_2'  
    }
   stages{
    stage('CompileandRunSonarAnalysis') {
            steps {	
		  withSonarQubeEnv('sonar-devsecops') { 
                sh 'mvn clean verify sonar:sonar'
              }
		}
      } 
  }
}
