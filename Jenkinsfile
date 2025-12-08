pipeline {
    agent any

    tools {
        maven 'M3'   // Jenkins Maven installation
    }

    environment {
        NEXUS_REPO = "maven-snapshots"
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
                    JAR_FILE=target/demo-0.0.1-SNAPSHOT.jar
                    echo "Uploading \$JAR_FILE to Nexus..."

                    curl -v -u ${NEXUS_CREDENTIALS_USR}:${NEXUS_CREDENTIALS_PSW} \
                      --upload-file \$JAR_FILE \
                      ${NEXUS_URL}/repository/${NEXUS_REPO}/com/example/demo/0.0.1-SNAPSHOT/demo-0.0.1-SNAPSHOT.jar
                """
            }
        }
    }
}

