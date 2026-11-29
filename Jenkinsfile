pipeline {

		agent {
				label {
						label 'slave-2'
						customWorkspace '/mnt/deploy'
				}
			}

		tools {
			     maven 'apache-maven-3.10.2'
			 }
			
		stages {
		
				//stage ('git-clone') {
					
						//steps {
							//	sh 'sudo git clone https://github.com/ash-1405/project.git'
						//}
			//	}
				
				stage ('mvn-build') {
				
						steps {
								sh 'sudo rm -rf /root/.m2/repository'
								sh 'mvn clean package'
							}
				}
				
				stage ('deploy') {
				
						steps {
								sh 'sudo cp target/LoginWebApp.war /mnt/servers/apache-tomcat-11.0.29/webapps'
								echo 'war deployed'
						}
				}
		}
}
