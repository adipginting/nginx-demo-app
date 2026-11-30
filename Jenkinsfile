
pipeline {
    agent {
        kubernetes {
            defaultContainer 'buildkit'
            yaml '''
apiVersion: v1
kind: Pod
spec:
  nodeSelector:
    workload: ci
  tolerations:
    - key: dedicated
      operator: Equal
      value: ci
      effect: NoSchedule
  hostUsers: false
  automountServiceAccountToken: false
  securityContext:
    runAsUser: 1000
    runAsGroup: 1000
    runAsNonRoot: true
    fsGroup: 1000
    seccompProfile:
      type: RuntimeDefault
    seLinuxOptions:
      type: container_userns_t
      level: "s0:c101,c987"
  containers:
    - name: jnlp
      image: jenkins/inbound-agent:3391.va_37fa_a_305d6d-1-jdk25
      securityContext:
        privileged: false
        allowPrivilegeEscalation: false
        capabilities:
          drop: [ALL]
      resources:
        requests:
          cpu: 100m
          memory: 128Mi
        limits:
          cpu: 500m
          memory: 384Mi

    - name: buildkit
      image: moby/buildkit:v0.35.1-rootless
      command: [sleep]
      args: ['3600']
      securityContext:
        privileged: false
        procMount: Unmasked
        seccompProfile:
          type: Localhost
          localhostProfile: profiles/buildkit-v3.json
      env:
        - name: BUILDKITD_FLAGS
          value: '--oci-worker-snapshotter=native'
      resources:
        requests:
          cpu: 200m
          memory: 256Mi
        limits:
          cpu: '1'
          memory: 768Mi
      volumeMounts:
        - name: buildkit-data
          mountPath: /home/user/.local/share/buildkit
  volumes:
    - name: buildkit-data
      emptyDir:
        sizeLimit: 2Gi
'''
        }
    }

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
    }

    environment {
        REGISTRY = 'registry.industrialisasi.com'
        IMAGE_NAME = 'nginx-demo-app'
    }

    stages {
        stage('Checkout') {
            steps {
                container('jnlp') {
                    checkout scm
                    script {
                        env.IMAGE_TAG = sh(
                            script: 'git rev-parse HEAD',
                            returnStdout: true
                        ).trim()
                    }
                }
            }
        }

        stage('Verify Security') {
            steps {
                sh '''
set -eu

id
cat /proc/self/uid_map
cat /proc/self/gid_map
cat /proc/self/attr/current

test "$(id -u)" -eq 1000

awk '$1 == 0 && $2 != 0 && $3 == 262144 {ok=1} END {exit !ok}' /proc/self/uid_map
awk '$1 == 0 && $2 != 0 && $3 == 262144 {ok=1} END {exit !ok}' /proc/self/gid_map

grep -q ':container_userns_t:' /proc/self/attr/current

awk '$1 == "Seccomp:" && $2 == 2 {ok=1} END {exit !ok}' /proc/self/status

echo "Security checks passed."
'''
            }
        }

        stage('Validate Application') {
            steps {
                sh '''
set -eu

test -s Dockerfile
test -s index.html
grep -q '<h1>' index.html
'''
            }
        }

        stage('Build and Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'registry-credentials',
                        usernameVariable: 'REGISTRY_USER',
                        passwordVariable: 'REGISTRY_PASSWORD'
                    )
                ]) {
                    sh '''
set +x
set -eu

umask 077

export DOCKER_CONFIG="$(mktemp -d)"
trap 'rm -rf "$DOCKER_CONFIG"' EXIT

AUTH=$(printf '%s:%s' "$REGISTRY_USER" "$REGISTRY_PASSWORD" | base64 | tr -d '\\n')

printf '{"auths":{"%s":{"auth":"%s"}}}' \
  "$REGISTRY" "$AUTH" > "$DOCKER_CONFIG/config.json"

unset AUTH REGISTRY_USER REGISTRY_PASSWORD

buildctl-daemonless.sh build \
  --frontend dockerfile.v0 \
  --local context=. \
  --local dockerfile=. \
  --output "type=image,name=$REGISTRY/$IMAGE_NAME:$IMAGE_TAG,push=true"
'''
                }
            }
        }
    }

    post {
        success {
            echo "Published: ${env.REGISTRY}/${env.IMAGE_NAME}:${env.IMAGE_TAG}"
        }

        failure {
            echo 'Application build failed.'
        }
    }
}
