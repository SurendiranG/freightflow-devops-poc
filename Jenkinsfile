pipeline {
    agent any

    stages {
       stage('Validate') {
           steps {
              sh '''
              echo "Starting the FreightFlow-Pipeline deployment...."

# 1. Check that the source files exist

                if [ ! -f "$WORKSPACE/index.html" ]; then
                   echo "ERROR: index.html not found in Jenkins workspace"
                   exit 1
                fi

                if [ ! -f "$WORKSPACE/version.txt" ]; then
                   echo "ERROR: version.txt not found in Jenkins workspace"
                   exit 1
                fi


# 2. Read the release version from the repo

                 VERSION=$(cat "$WORKSPACE/version.txt")
                   echo "Release version: $VERSION"

# 3. Validate: index.html must match version.txt

                  if ! grep -q "Version $VERSION" "$WORKSPACE/index.html"; then
                     echo "ERROR: index.html does not contain Version $VERSION"
                     exit 1
                  fi
             '''
          }  
       }
   

        stage('Package') {             
          steps {
              sh '''
                 VERSION=$(cat "$WORKSPACE/version.txt")
            echo "Packaging freightflow-$VERSION.tar.gz"
            rm -f freightflow-*.tar.gz
            tar -czf "freightflow-$VERSION.tar.gz" index.html version.txt
        '''
        archiveArtifacts artifacts: 'freightflow-*.tar.gz', fingerprint: true
             }
         }

        stage('Approval UAT') {
            steps {
                input message: 'Is the package ready to go to UAT?', ok: 'Yes, go ahead', submitter: 'Manager'
            }
        }

        stage('Deploy UAT') {
            steps {
                sh '''
                   VERSION=$(cat "$WORKSPACE/version.txt")
                        echo "Deploying UAT version: $VERSION"
                   cp "$WORKSPACE/index.html" /var/www/uat/index.html
               '''
            }
        }

        stage('Verify UAT') {
            steps {
                sh '''
                   VERSION=$(cat "$WORKSPACE/version.txt")
            echo "Expected UAT version: $VERSION"

            if ! curl -sf http://localhost:8081/index.html | grep -q "Version $VERSION"; then
                echo "ERROR: UAT site does not show Version $VERSION"
                exit 1
            fi

            echo "SUCCESS: UAT site shows Version $VERSION"

                '''
            }
        }

         stage('Approval Live') {
            steps {
                input message: 'Is the package ready to go to LIVE?', ok: 'Yes, go ahead', submitter: 'CEO'
            }
        }

            stage('Deploy Live') {
                   steps {
                sh '''
                    VERSION=$(cat "$WORKSPACE/version.txt")
                    echo "Deploying Live version: $VERSION"
                    cp "$WORKSPACE/index.html" /var/www/html/index.html
               '''
            }
        }
  
             stage('Verify Live') {
                    steps {
                sh '''
                   VERSION=$(cat "$WORKSPACE/version.txt")
            echo "Expected Live version: $VERSION"

            if ! curl -sf http://localhost/index.html | grep -q "Version $VERSION"; then
                echo "ERROR: Live site does not show Version $VERSION"
                exit 1
            fi

            echo "SUCCESS: Live site shows Version $VERSION"

                '''
            }
        }


    }

            
    post {
        success {
            echo 'The Build finished and the Website was verified.'
        }
        failure {
            echo 'The Build failed. Read the log of the red stage.'
        }
        aborted {
            echo 'The release was stopped.'
        }
    }
    
}
