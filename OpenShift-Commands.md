## OpenShift commands

# Remove all components for an application like sonarqube
```
oc delete service sonarqube; 
oc delete deploymentconfigs sonarqube; 
oc delete route sonarqube; 
oc delete imagestreams sonarqube; 
oc delete pvc sonarqube-data
```