pipeline {

		agent {
				label {
						label 'slave-2'
						customWorkspace '/mnt/deploy'
				}
			}

		environment {
        				MAVEN = '/mnt/build-tool/apache-maven-3.10.2/bin'
    				}

		options {
				skipDeafultCheckout(true)
		}
			
		stages {

			   stage ('clean-wsp') {

						steps {
								deleteDir()
						}
				}
		
				stage ('git-clone') {
					
						steps {
								sh 'sudo git clone https://github.com/ash-1405/project.git'
						}
				}
				
				stage ('mvn-build') {
				
						steps {
								sh 'sudo rm -rf /root/.m2/repository'
								sh 'sudo mvn clean package'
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
