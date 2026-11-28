pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
        timestamps()
        timeout(time: 45, unit: "MINUTES")
        buildDiscarder(logRotator(numToKeepStr: "10"))
    }

    environment {
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '630702276489'
        ECR_REPOSITORY = 'hotstar-clone'
        ECR_REGISTRY = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
    }

    stages {

        stage('Checkout') {
            steps {
                deleteDir()
                git branch: 'main',
                    url: 'https://github.com/aakashrsethi39/hotstar-devsecops.git'

                script {
                    env.IMAGE_TAG = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()

                    if (!env.IMAGE_TAG) {
                        error('IMAGE_TAG could not be determined from Git')
                    }

                    echo "Git commit SHA: ${env.IMAGE_TAG}"
                } 
            }
        }

        stage('SonarQube Scan') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                                -Dsonar.projectKey=hotstar-clone \
                                -Dsonar.sources=app \
                                -Dsonar.exclusions=app/node_modules/**,app/build/**,**/zap-report.*,**/*-report.*
                        """
                    }
                }
            }
        }

        stage('SonarQube Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Trivy Filesystem Scan') {
            steps {
                sh '''
                    trivy fs \
		      --scanners vuln \
                      --severity HIGH,CRITICAL \
		      --ignorefile .trivyignore \
                      --exit-code 1 \
                      .
                '''
            }
        }

        stage('Docker Build') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'tmdb-api-key',
                        variable: 'TMDB_API_KEY'
                    )
                ]) {
                    sh '''
                        docker build \
			  --pull \
                          --build-arg REACT_APP_TMDB_API_KEY="$TMDB_API_KEY" \
                          -t ${ECR_REPOSITORY}:${IMAGE_TAG} \
                          .
                    '''
                }
            }
        }

        stage('Trivy Image Scan') {
            steps {
                sh '''
                    trivy image \
                      --severity HIGH,CRITICAL \
                      --exit-code 1 \
                      ${ECR_REPOSITORY}:${IMAGE_TAG}
                '''
            }
        }

	stage('Docker Scout Scan') {
            steps {
                sh '''
                    set -eu

                    REPORT="$WORKSPACE/scout-report.sarif.json"
                    rm -f "$REPORT"

                    echo "Running Docker Scout vulnerability scan..."

                    docker scout cves \
                        --only-severity high,critical \
                        --format sarif \
                        --output "$REPORT" \
                        "${ECR_REPOSITORY}:${IMAGE_TAG}"

                    test -s "$REPORT"

                    echo "Validating Docker Scout report..."

                    jq -e '
                        .version == "2.1.0" and
                        (.runs | type == "array" and length > 0) and
                        all(.runs[];
                            .tool.driver.name == "docker scout" and
                            (.results | type == "array") and
                            all(.results[];
                                (.ruleId | type == "string" and length > 0)
                            )
                        )
                    ' "$REPORT"

                    echo "Checking unapproved vulnerabilities..."

                    UNAPPROVED=$(jq '
                        [
                            .runs[].results[]
                            | .ruleId
                            | select(. != "CVE-2026-107496")
                            | select(. != "CVE-2026-88823")
                            | select(. != "CVE-2026-95692")
                            | select(. != "CVE-2026-95691")
                            | select(. != "CVE-2026-107891")
                        ] | unique
                    ' "$REPORT")

                    echo "$UNAPPROVED"

                    echo "$UNAPPROVED" | jq -e 'length == 0'

                    echo "Docker Scout security gate passed."
               '''
            }
        }

        stage('ECR Login') {
            steps {
                sh '''
                    aws ecr get-login-password \
                      --region ${AWS_REGION} | \
                    docker login \
                      --username AWS \
                      --password-stdin \
                      ${ECR_REGISTRY}
                '''
            }
        }

        stage('Tag Image') {
            steps {
                sh '''
                    docker tag \
                      ${ECR_REPOSITORY}:${IMAGE_TAG} \
                      ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}
                '''
            }
        }

        stage('Push to ECR') {
            steps {
                sh '''
                    docker push \
                      ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}
                '''
            }
        }

        stage('Update GitOps Manifest') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'github-infra-write',
                        usernameVariable: 'GIT_USERNAME',
                        passwordVariable: 'GIT_TOKEN'
                    )
                ]) {
                    sh '''
                        set -e

                        echo "Cloning GitOps repository..."

                        rm -rf infra-repo

			git -c credential.helper='!f() { echo "username=$GIT_USERNAME"; echo "password=$GIT_TOKEN"; }; f' \
                            clone \
                            https://github.com/aakashrsethi39/hotstar-dev-secops.git \
                            infra-repo

                        cd infra-repo

                        echo "Updating Kubernetes image to ${IMAGE_TAG}..."

                        sed -i "s|image: .*hotstar-clone.*|image: ${ECR_REGISTRY}/hotstar-clone:${IMAGE_TAG}|" k8s/deployment.yaml

                        echo "Updated image:"
                        grep "image:" k8s/deployment.yaml

                        git config user.name "Jenkins"
                        git config user.email "jenkins@localhost"

                        git add k8s/deployment.yaml

                        if git diff --cached --quiet; then
                            echo "No image change detected."
                            exit 0
                        fi

                        git commit -m "Update Hotstar image to ${IMAGE_TAG}"

                        echo "Pushing GitOps change..."

                        git -c credential.helper='!f() { echo "username=$GIT_USERNAME"; echo "password=$GIT_TOKEN"; }; f' \
                            push origin main

                        echo "GitOps repository updated successfully."
                    '''
                }
            }
        }
        stage('Post-Deployment Verification') {
            steps {
                sh '''
                    set -e

                    echo "Waiting for Argo CD to deploy image ${IMAGE_TAG}..."

                    EXPECTED_IMAGE="${ECR_REGISTRY}/hotstar-clone:${IMAGE_TAG}"

                    for i in $(seq 1 60); do

                        CURRENT_IMAGE=$(kubectl -n hotstar get deployment hotstar-clone \
                            -o jsonpath='{.spec.template.spec.containers[0].image}' \
                            2>/dev/null || true)

                        echo "Current image: ${CURRENT_IMAGE}"

                        if [ "$CURRENT_IMAGE" = "$EXPECTED_IMAGE" ]; then
                            echo "Argo CD has deployed the expected image."
                            break
                        fi

                        if [ "$i" -eq 60 ]; then
                            echo "ERROR: Argo CD did not deploy ${EXPECTED_IMAGE}"
                            exit 1
                        fi

                        echo "Waiting for Argo CD reconciliation..."
                        sleep 5
                    done

                    echo "Waiting for Kubernetes rollout..."

                    kubectl -n hotstar rollout status deployment/hotstar-clone --timeout=180s

                    echo "Checking deployment..."
                    kubectl -n hotstar get deployment hotstar-clone

                    echo "Checking pods..."
                    kubectl -n hotstar get pods -l app=hotstar-clone -o wide

                    echo "Checking service..."
                    kubectl -n hotstar get svc hotstar-clone

                    echo "Waiting for LoadBalancer hostname..."

                    ALB_URL=""

                    for i in $(seq 1 30); do
                        ALB_URL=$(kubectl -n hotstar get ingress hotstar-ingress \
                            -o jsonpath='{.status.loadBalancer.ingress[0].hostname}' \
                            2>/dev/null || true)

                        if [ -n "$ALB_URL" ]; then
                            break
                        fi

                        echo "LoadBalancer hostname not available yet..."
                        sleep 10
                    done

                    if [ -z "$ALB_URL" ]; then
                        echo "ERROR: LoadBalancer hostname was not assigned."
                        exit 1
                    fi

                    echo "Application URL: http://${ALB_URL}"

                    echo "Checking HTTP response..."

                    HTTP_STATUS=$(curl -L -s -o /dev/null \
                        -w "%{http_code}" \
                        --max-time 15 \
                        "http://${ALB_URL}/")

                    echo "HTTP status: ${HTTP_STATUS}"

                    if [ "$HTTP_STATUS" -lt 200 ] || [ "$HTTP_STATUS" -ge 400 ]; then
                        echo "ERROR: Application health check failed."
                        exit 1
                    fi

                    echo "Application verification successful."
                '''
            }
        }

        stage('OWASP ZAP DAST') {
            steps {
                sh '''
                    set -eu

                    REPORT="$WORKSPACE/zap-report.json"
                    rm -f "$REPORT"

                    ALB_URL=$(kubectl -n hotstar get ingress hotstar-ingress \
                        -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')

                    test -n "$ALB_URL"

                    echo "Scanning: http://${ALB_URL}"

                    /opt/zap/zap.sh \
                        -cmd \
                        -port 8090 \
                        -quickurl "http://${ALB_URL}" \
                        -quickout "$REPORT" \
                        -quickprogress

                    test -s "$REPORT"

                    echo "Validating ZAP report..."

                    jq -e --arg target "http://${ALB_URL}" '
                        (.site | type == "array" and length > 0) and
                        any(.site[]; .["@name"] == $target) and
                        all(.site[];
                            (.alerts | type == "array") and
                            all(.alerts[];
                                (.riskcode | tostring |
                                    IN("0", "1", "2", "3"))
                            )
                        )
                    ' "$REPORT"

                    echo "ZAP findings:"

                    jq '
                       [.site[].alerts[] | (.riskcode | tostring)]
                       | group_by(.)
                       | map({
                           riskcode: .[0],
                           count: length
                       })
                    ' "$REPORT"

                    HIGH_COUNT=$(jq '
                        [
                            .site[].alerts[]
                            | select((.riskcode | tostring) == "3")
                        ] | length
                    ' "$REPORT")

                    echo "High-risk findings: ${HIGH_COUNT}"

                    if [ "$HIGH_COUNT" -gt 0 ]; then
                        echo "ERROR: ZAP found HIGH-risk vulnerabilities."
                        exit 1
                    fi

                    echo "ZAP security gate passed."
               '''
            }
        }

    }

    post {
        always {
            archiveArtifacts \
                artifacts: 'zap-report.json, scout-report.sarif.json',
                allowEmptyArchive: true
        }
    }
}
