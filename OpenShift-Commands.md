## OpenShift commands

## Remove all components for an application like sonarqube
```
oc delete service sonarqube; 
oc delete deploymentconfigs sonarqube; 
oc delete route sonarqube; 
oc delete imagestreams sonarqube; 

## Delete Volume and PVC
oc delete pv sonarqube-data
oc delete pvc sonarqube-data
```

## Create Volumes and Persistent volumes in AWS
```
### Create Volumes first ###
oc create -f config/sonarqube-logs-volume.yaml
oc create -f config/sonarqube-extensions-volume.yaml
oc create -f config/sonarqube-temp-volume.yaml 

### Create Persistent Volume Claims ###
oc create -f config/sonarqube-logs-volume.yaml
oc create -f config/sonarqube-logs-volume.yaml
oc create -f config/sonarqube-logs-volume.yaml
