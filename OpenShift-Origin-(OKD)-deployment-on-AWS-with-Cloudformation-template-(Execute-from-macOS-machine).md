### OpenShift Origin (OKD) deployment on AWS with Cloudformation template (Execute from macOS machine)
1. Create a directory for this project like `OpenShiftDemo` and make sure to save use this in all steps and save all files here.
2. Create a KeyValue pair to access EC2 instances that will be created in the next steps. Make sure to download the `<keyvaluename>.pem` and store it in your project directory
3. Create and upload [Cloud Formation Template](https://github.com/pavankjadda/BookStore/wiki/CloudFormationTemplateOpenShift.yaml) to S3
4. Create Cloud Formation OpenShift cluster with following command. This may take a while
```
aws cloudformation create-stack  --region <your_region_name>  --stack-name <your_stack_name> --template-url <Cloudformation template URl, must be S3 URL>  --parameters   ParameterKey=AvailabilityZone,ParameterValue=<AvailabilityZone value> ParameterKey=KeyName,ParameterValue=<KeyValue pair name created in above step> --capabilities=CAPABILITY_IAM 
```
5. Install [ansible](https://www.ansible.com/) with the following command
```
$ brew install ansible
```
6. Create a file `prepare.yml` in your project directory and file content shown [here](https://github.com/pavankjadda/BookStore/wiki/prepare.yml).
7. Create a file named `ansibleopenshiftsysdighost ` with the content from [here](https://github.com/pavankjadda/BookStore/wiki/AnsibleOpenshiftSysdighost)
8. Go to `/Users/<username>/.ssh/known_hosts` on macOS and delete contents related previous cluster installation. If you do not have any entries related previous cluster, go to step 14
9. Go to [EC2 Dashboard](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Home:) and click on running instances. Select `openshift-master` and click on Security Group (first one). Add Inbound firewall rule with type as `All traffic` to connect from your current IP Address.

10. Now select openshift-master instance again and copy IPV4 address. Try to SSH into host from your localhost. Repeat this step for openshift-worker1 and openshift-worker2
```
$ ssh -i "<Path to your KeyValue Certificate>" centos@<IPV4 address of the master node>
```
11. Repeat steps 9 and 10 for openshiftworker1 and openshiftworker2
12. Now add these IP Addresses in your machine by adding following content to `/etc/hosts` files
```
<Worker1 IP Address>  openshiftworker1
<Worker2 IP Address>  openshiftworker2
<Master IP Address> openshiftmaster
``` 

14. Download openshift-ansible from [here](https://github.com/openshift/openshift-ansible/releases/tag/openshift-ansible-3.9.74-1) and rename the folder to `openshift-ansible`
15. Now Run the prepare playbook with the following command
```
$ ansible-playbook prepare.yml -i "ansibleopenshiftsysdighost" --key-file "<certifcate name>"
```
16. Install OpenShift Prerequisites with following command
```
$ ansible-playbook -i ansibleopenshiftsysdighost --key-file "<certifcate name>" "/Users/pjadda/Downloads/demoproject/openshift-ansible/playbooks/prerequisites.yml"
```
17. Deploy OpenShift with the following command. This may take a while
```
$ ansible-playbook -i ansibleopenshiftsysdighost --key-file  "<certifcate name>" openshift-ansible/playbooks/deploy_cluster.yml -e openshift_disable_check=package_version,disk_availability,memory_availability
```
18. Once it's done, SSH into master node and see list of nodes
```
$ oc get nodes
```
19. Set the admin password for OpenShift web console
```
$ sudo htpasswd -b /etc/openshift/openshift-passwd admin <your_pass>
```
20. You should be able to access OpenShift Web console with following URL
[https://public-master-dns-name:8443](https://public-master-dns-name:8443)