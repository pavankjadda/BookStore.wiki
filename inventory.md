```
[OSEv3:children]
masters
etcd
nodes

[OSEv3:vars]
ansible_ssh_user=centos
ansible_sudo=true
ansible_become=true
deployment_type=origin
os_sdn_network_plugin_name='redhat/openshift-ovs-multitenant'
openshift_install_examples=true
openshift_docker_options='--selinux-enabled --insecure-registry 172.30.0.0/16'
openshift_master_identity_providers=[{'name': 'htpasswd_auth', 'login': 'true', 'challenge': 'true', 'kind': 'HTPasswdPasswordIdentityProvider'}]
openshift_master_htpasswd_users={'xadmin':'$apr1$phVYk0n5$pwDhse.VyQpcdersYcCVB','admin' : '$apr1$RUikUaj7$aaXQpOJDaSo4I98UZS82n.'}
openshift_master_default_subdomain=apps.<Master Node DNS Name>
openshift_master_cluster_public_hostname=<Master Node DNS Name>
openshift_master_cluster_hostname=<Master Node DNS Name>
openshift_disable_check=disk_availability,docker_storage,memory_availability
openshift_hosted_router_selector='node-role.kubernetes.io/infra=true'

openshift_clusterid=demoproject
# AWS (Using API Credentials)
openshift_cloudprovider_kind=aws
openshift_cloudprovider_aws_access_key=<access_key>
openshift_cloudprovider_aws_secret_key=<secrey_key>
openshift_master_bootstrap_auto_approve=true

[masters]
<Master Node Internal IP or DNS Name>

[etcd]
<Master Node Internal IP or DNS Name>
[nodes]
<Master Node Internal IP or DNS Name> openshift_node_group_name='node-config-master-infra' openshift_schedulable=true
<Worker1 Node Internal IP or DNS Name> openshift_node_group_name='node-config-compute'
<Worker2 Node Internal IP or DNS Name> openshift_node_group_name='node-config-compute'


```