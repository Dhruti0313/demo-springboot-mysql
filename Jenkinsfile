pipeline {
    agent any

    tools {
        maven 'M3'   // This is the Maven installation Jenkins is already using
    }

    environment {
        NEXUS_REPO = "maven-releases"
        NEXUS_URL  = "http://nexus-service.default.svc.cluster.local:8081"
        NEXUS_CREDENTIALS = credentials('nexus-creds')
    }

    stages {

        stage('Build Maven Project') {
            steps {
                sh 'mvn -B clean package -DskipTests'
            }
        }

        stage('Upload Artifact to Nexus') {
            steps {
                sh """
                    mvn deploy:deploy-file \
                      -DgroupId=com.example \
                      -DartifactId=demo \
                      -Dversion=0.0.1-SNAPSHOT \
                      -Dpackaging=jar \
                      -Dfile=target/demo-0.0.1-SNAPSHOT.jar \
                      -DrepositoryId=nexus \
                      -Durl=${NEXUS_URL}/repository/${NEXUS_REPO}/ \
                      -Dusername=${NEXUS_CREDENTIALS_USR} \
                      -Dpassword=${NEXUS_CREDENTIALS_PSW}
                """
            }
        }
    }
}


