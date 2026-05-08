pipeline{
    agent{
        label 'built-in'
    }
    tools{
        maven 'Maven'
    }
    stages{
        stage('clone repo'){
            steps{
                git branch: 'master', url: 'https://github.com/Shantanumajan6/project.git'
            }
        }
        stage('build'){
            steps{
                sh 'mvn clean package'
            }
        }
        stage('upload to s3'){
            steps{
                sh 'aws s3 cp target/*.war  s3://my-jenkins-war/ --region ap-south-1'
            }
        }
        stage('trigger slave job'){
            steps{
                build job: 'job-on-slave', wait: true
            }
        }
    }
}
