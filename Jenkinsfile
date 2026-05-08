pipeline{
    agent{
        label 'slave'
    }
    stages{
        stage('download war'){
            steps{
                sh 'aws s3 cp s3://my-jenkins-war/LoginWebApp.war ./LoginWebApp.war --region ap-south-1'
            }
        }
        stage('deploy to tomcat'){
            steps{
                sh 'cp ./LoginWebApp.war /mnt/servers/apache-tomcat-10.1.54/webapps/'
            }
        }
    }
}
