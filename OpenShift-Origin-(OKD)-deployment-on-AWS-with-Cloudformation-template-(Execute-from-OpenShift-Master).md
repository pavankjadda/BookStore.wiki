### OpenShift Origin (OKD) deployment on AWS with Cloudformation template (Execute from OpenShift Master)
1. Create a project directory for this project like `OpenShiftDemo` and make sure to save use this in all steps and save all files here.
2. Create a KeyValue pair to access EC2 instances that will be created in the next steps. Make sure to download the `<keyvaluename>.pem` and store it in your project directory
3. Create and upload [Cloud Formation Template](https://github.com/pavankjadda/BookStore/wiki/CloudFormationTemplateOpenShift.yaml) to S3
4. Create Cloud Formation OpenShift cluster with following command. This may take a while
```
aws cloudformation create-stack  --region <your_region_name>  --stack-name <your_stack_name> --template-url <Cloudformation template URl, must be S3 URL>  --parameters   ParameterKey=AvailabilityZone,ParameterValue=<AvailabilityZone value> ParameterKey=KeyName,ParameterValue=<KeyValue pair name created in above step> --capabilities=CAPABILITY_IAM 
```
5. SSH to master node with the following command. Get master node IP from EC2 console
```
ssh -i <key_name.pem> centos@public_hostname_master_node
```
6. Create inventory file on master node with following [content](https://github.com/pavankjadda/BookStore/wiki/inventory). Make sure replace Master node DNS values and Internal IP addresses with your values. Please see this [medium post](https://medium.com/@maanadev/how-to-deploy-openshift-origin-on-aws-8bc336d2c5e3) for reference
7. Create prepare.yml file with the content mentioned [here](https://github.com/pavankjadda/BookStore/wiki/prepare.yml)

8. Now install the following applications on master node. Try with sudo if you get access denied error, try with sudo
```
$ yum -y install git

$ yum install epel-release
$ yum -y install python-pip

$ pip install ansible==2.6.5

$ git clone https://github.com/openshift/openshift-ansible
$ cd openshift-ansible
$ git checkout release-3.11
``` 
9. The directory structure should be like below on master node home directory
```
$ ls
 demoproject-key.pem  inventory  openshift-ansible  prepare.yml
```

10. Add Cluster Id (Stack Name) as a tag to all instances(nodes), VPC, Security groups and Subnets in EC2 console. Use following values as key value pair

Key = **kubernetes.io/cluster/egi**s
Value = **owned**

10. Run the prepare.yml script
```
ansible-playbook prepare.yml -i inventory --key-file <ssh_key.pem>

```
11. Run Openshift ansible prerequisites.yml,
```
ansible-playbook openshift-ansible/playbooks/prerequisites.yml -i inventory --key-file <ssh_key.pem>
```
12. Deploy the cluster, this may take a while
```
ansible-playbook openshift-ansible/playbooks/deploy_cluster.yml -i inventory --key-file <ssh_key.pem>
```
13. If above step failed, fix the issue and re run the suggested step

14. Go to [EC2 Dashboard](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Home:) and click on running instances. Select `openshift-master` and click on Security Group (first one). Add Inbound firewall rule with type as `All traffic` to connect from your current IP Address.


15. Once it's done, SSH into master node and see list of nodes
```
$ oc get nodes
```

16. You should be able to access OpenShift Web console with following URL
[https://public-master-dns-name:8443](https://public-master-dns-name:8443)