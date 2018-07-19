Start OpenShift cluster on CentOS 7 using OpenShift Origin

## Step 1: OpenShift Prerequisite 
1.	Get a Virtual Machine with 16 gigs of ram minimum running CentOS  7.5.1804
2.	Install centos-release-openshift-origin and epel repositories:
        `yum -y install centos-release-openshift-origin epel-release`
         centos-release-openshift-origin repo provides origin-docker-excluder package
         epel repo provides newer ansible package than is provided in default CentOS repositories, which is 
 required to install OpenShift.
3.	Install prerequisite packages:
	`yum -y install docker git ansible pyOpenSSL python-cryptography python-lxml java-1.8.0-openjdk-headless patch httpd-tools origin-docker-excluder awscli`
4.	Create a separate CentOS user account for creating projects: `useradd <username>`
5.	Add above user to sudoers (add to wheel group: `usermod -a -G wheel <username>`)
6.	Configure /etc/hosts file: add line `"<host ip-addr>    <hostname> console console.localhost"`
7.	Modify Openshift subdomain in master-config.yaml (should be located at /etc/origin/master/master-config.yaml). Openshift provides DNS naming for services that can be accessed by the domain name. **I couldn't find this file**
          
             `routingConfig:`
             `subdomain: dev.bcmcgroup.com`
               `https://docs.openshift.com/enterprise/3.0/install_config/install/deploy_router.html#customizing-the-default-routing-subdomain`

## Step 2: Installing OpenShift
1.	OpenShift Origin depends on origin-docker-excluder. The current version of OpenShift Origin, 3.10, doesn't have a corresponding origin-docker-excluder.
2.	Download the 3.9 release of OpenShift Origin. Clone the repository from Github. `git clone https://github.com/openshift/openshift-ansible.git --branch release-3.9`
3.	Unzip the archive, cd into the directory and run the following commands to install openshift (These commands may take a while):
	`sudo ansible-playbook -i inventory/hosts.localhost playbooks/prerequisites.yml`
	
    `sudo ansible-playbook -i inventory/hosts.localhost playbooks/deploy_cluster.yml`

## Step 3: Setting up your project
1.	Login as the non-root user created in Step 1 
2.	Execute the following command to create a user in openshift:
    	
```
"oc login -u <username>"
  Enter a password. 
```

3.	After logging in, create a flare project: oc new-project flare
4.	If you get permission denied to access Kube files, grant all users read access to these files. 
5.	Remove restriction for non-root users of containers that prohibits access to necessary mysql files.
6.	Try executing: `oadm policy add-scc-to-user anyuid -z default` , if you get access issue execute following commands.
``` 
	$ oc login -u system:admin
	$ oc adm policy add-cluster-role-to-user cluster-admin admin
```
7.	The alternative (positive confirmation) method is to add the policy by hand as follows:
8.	Execute: `sudo oc edit scc anyuid`
9.	Under the "users:" section, add the following line: "- system:serviceaccount:flare:default"
10.	Write and quit per standard vim commands.

## Step 4  Push your own Images to OpenShift
1.	Compile Flare and create Docker images 
2.	Next steps are to determine the docker registry address inside OpenShift. We will push the images created from the compilation into the OpenShift Registry 
3.	Login as the root user and run "oc login -u system:admin" 
4.	Run "`oc get services`" to get registry address. 
```              
             $ oc get services
              NAME               TYPE      CLUSTER-IP      EXTERNAL-IP    PORT(S)          AGE
              docker-registry ClusterIP 172.30.248.223    <none>              5000/TCP         28d
```
5.	Tag compiled images with the following information: <<docker registry ip>>/flare/flarecloud.<<foldername>>

           `docker tag <<Image ID>> 172.30.248.223:5000/flare/flarecloud.objects-in`
6.	Push Images to OpenShift Docker Registry

     `docker push 172.30.248.223:5000/flare/flarecloud.objects-in`
7.	Run "`oc get is`" to verify that images have been pushed to the OpenShift Docker Registry
8.	Modify deployment.yaml file under _kubernetes to tell open shift to pull image from the local registry 
              spec:
              containers:
                - image: 172.30.248.223:5000/flare/flarecloud.objects-in
9.	Utilize a yaml modification utility to make the changes to Yaml files easier  (wget https://github.com/mikefarah/yq/releases/download/1.15.0/yq_linux_amd64)

            sudo mv yq_linux_amd64 /usr/bin/yq
            yq w -i deployment.yaml spec.template.spec.containers.[0].image 172.30.248.223:5000/flare/flarecloud.objects-in  # command to modify yaml files.
10.	 There should be a set of scripts (ansible-playbook) to automate the process of modifying files. 
11.	The following command finds all the yaml files from FLAREcloud-infrastructure and executes an apply command on them. The command can be altered to delete as well.
        for o in `find . -name '*.yaml' | egrep "./(objects\-in|objects\-db|directory|directory\-db|authorization|authorization\-db|dpp\-validation\-py|secrets|secrets\-db|users|users\-  db|gateway|bus)/_kubernetes"`; do oc apply -f $o; done
12.	Use "watch os get pods" to monitor the status of running pods.  Note that I'm only running the essential components for FLARE.
13.	Continue to Step 6 for Networking Information 

## Step 5 Using Amazon ECR Images 
1.	To pull images from Amazon ECR, a valid AWS Key ID and Secret are required. These will be used to generate a secret YAML file to store in OpenShift.
2.	Download the files from the following link and save them in your home dir on the openshift server: Create AWS ECR Secret in Openshift Scripts
3.	Add execute permissions to oc_secrets.sh: chmod +x oc_secrets.sh
4.	Run the following command to generate ".js files"  need for the aws login command: 
5.	ansible-playbook -e "aws_region=<<region>> aws_access_key_id=<<key-id>> aws_secret_access_key=<<access_key>>" aws_ecr_ansible.yml
6.	Login into your openshift account and then execute oc_secrets: sudo ./oc_secrets.sh 
7.	Execute "oc get secrets" to verify secret has been created
                 [hmorcos@hanyvm aws-ecr]$ oc get secrets
                 NAME         TYPE                                      DATA               AGE
                 aws-ecr kubernetes.io/dockerconfigjson    1                       4d
8.	Don't change the Yaml files, it's good as it is. 
9.	The following command finds all the yaml files from FLAREcloud-infrastructure and executes an apply command on them. The command can be altered to delete as well.
        for o in `find . -name '*.yaml' | egrep "./(objects\-in|objects\-db|directory|directory\-db|authorization|authorization\-db|dpp\-validation\-py|secrets|secrets\-db|users|users\-  db|gateway|bus)/_kubernetes"`; do oc apply -f $o; done
10.	Remember that aws-ecr secret times out when you attempt to connect to Amazon next time. Re-run the script (sudo ./oc_secrets.sh) to login and retrieve a new docker token.

## Step 6 Networking - Connecting to Gateway
1.	Run "`oc get services`" and locate the "CLUSTER-IP" for gateway 
2.	You will be able to do "`curl https://<<gateway-cluterip>>:8001/taxii --insecure`" 
3.	To make connection available outside of your CentOS environment run the following command:
                while [ 1 ]; do nc -l 0.0.0.0 8001 -c 'nc <<gateway cluster ip>> 8001'; done
                 The "netcat" command will proxy the connection between your remote host and the OpenShift Installation. The Bug is documented at "https://bugzilla.redhat.com/show_bug.cgi?id=1461477"

