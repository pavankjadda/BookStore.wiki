## Start Docker Registry
  Create a registry with two replicas if it does not exist
  
  `oc adm registry --replicas=2`



## Examples:
  #### Check if default Docker registry ("docker-registry") has been created
  `oc adm registry --dry-run`
  
  #### See what the registry will look like if created
 ` oc adm registry -o yaml`
  
  #### Create a registry with two replicas if it does not exist
 ` oc adm registry --replicas=2`
  
  #### Use a different registry image
  `oc adm registry --images=myrepo/docker-registry:mytag`
  
  #### Enforce quota and limits on images
   `  oc adm registry --enforce-quota`