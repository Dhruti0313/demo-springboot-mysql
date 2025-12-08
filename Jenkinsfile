pipeline {
    agent any

    environment {
        MVN_HOME = "/usr/bin/mvn"
        NEXUS_REPO = "maven-releases"
        NEXUS_URL  = "http://nexus-service.default.svc.cluster.local:8081"
        NEXUS_CREDENTIALS = credentials('nexus-creds')
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/dhrutipatel/demo-springboot-mysql.git'
            }
        }

        stage('Build Maven Project') {
            steps {
                sh "mvn -B clean package"
            }
        }

        stage('Upload Artifact to Nexus') {
            steps {
                sh """
                mvn deploy:deploy-file \
                  -DgroupId=com.example \
                  -DartifactId=demo \
                  -Dversion=1.0.0 \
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

