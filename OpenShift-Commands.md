## OpenShift commands

## Remove all components for an application like sonarqube
```
## Delete Sonarqube
oc delete service sonarqube; 
oc delete deploymentconfigs sonarqube; 
oc delete route sonarqube; 
oc delete imagestreams sonarqube; 

## Delete Sonarqube-postgresql
oc delete service sonarqube-postgresql; 
oc delete deploymentconfigs sonarqube-postgresql; 
oc delete route sonarqube-postgresql; 
oc delete imagestreams sonarqube-postgresql; 

## Delete Volume and PVC
oc delete pv sonarqube-data
oc delete pvc sonarqube-data
```

## Create Volumes and Persistent volumes in AWS
```
### Create Volumes first ###
oc create -f config/sonarqube-postgresql-volume.yaml 
oc create -f config/sonarqube-data-volume.yaml
oc create -f config/sonarqube-logs-volume.yaml
oc create -f config/sonarqube-extensions-volume.yaml
oc create -f config/sonarqube-temp-volume.yaml 


### Create Persistent Volume Claims ###
oc create -f config/sonarqube-postgresql-pvc-claim.yaml 
oc create -f config/sonarqube-data-pvc-claim.yaml
oc create -f config/sonarqube-logs-pvc-claim.yaml
oc create -f config/sonarqube-extensions-pvc-claim.yaml
oc create -f config/sonarqube-temp-pvc-claim.yaml
```

## Delete Volumes and PVC in AWS
```
oc delete pv sonarqube-data
oc delete pv sonarqube-logs
oc delete pv sonarqube-extensions
oc delete pv sonarqube-temp
oc delete pv sonarqube-postgresql

oc delete pvc sonarqube-data
oc delete pvc sonarqube-logs
oc delete pvc sonarqube-extensions
oc delete pvc sonarqube-temp
oc delete pvc sonarqube-postgresql
```