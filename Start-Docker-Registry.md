## Start Docker Registry
  Create a registry with two replicas if it does not exist
  
  `$oc adm registry --replicas=2`



### Examples:
  #### Check if default Docker registry ("docker-registry") has been created
  `$oc adm registry --dry-run`
  
  #### See what the registry will look like if created
 ` $oc adm registry -o yaml`
  
  #### Create a registry with two replicas if it does not exist
 ` $oc adm registry --replicas=2`
  

## Login into docker registry
 `$oc login -u developer -p <access key obtained through $(oc whoami -t)> <registry url obtained through $(minishift openshift registry)>`
