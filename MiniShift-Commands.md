## Start, Stop and Delete Minishift VM
    $minishift start
    $minishift stop
    $minishift delete
## Access docker containers via Minishift
    $minishift ssh -- docker ps

## Minishift Docker daemon
Access Docker daemon directly without specifying minishift command every time
```
$ minishift docker-env
export DOCKER_TLS_VERIFY="1"
export DOCKER_HOST="tcp://192.168.99.101:2376"
export DOCKER_CERT_PATH="/Users/john/.minishift/certs"
export DOCKER_API_VERSION="1.24"
# Run this command to configure your shell:
# eval $(minishift docker-env)```