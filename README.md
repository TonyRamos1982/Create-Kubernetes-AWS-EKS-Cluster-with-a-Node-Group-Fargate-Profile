# Create-Kubernetes-AWS-EKS-Cluster-with-a-Node-Group-&-Fargate-Profile
Create EKS cluster (Control Plane Nodes). Create Node Group for Worker Nodes and attach to EKS cluster. Create Fargate profile and deploy sample application.

## Technologies Used:
- Kubernetes
- AWS-EKS
- AWS-Fargate

## Overview of Project

- Create EKS IAM Role
- Create VPC with Cloudformation Template for Worker Nodes
- Create EKS cluster (Control Plane Nodes)
- Connect kubectl to EKS cluster
- Create EC2 AIM Role for Node Group
- Create Node Group for Worker Nodes and attach to EKS cluster
- Configure Auto-Scaling of worker nodes
- Deploy a sample application to EKS cluster
- Create Fargate IAM Role 
- Create Fargate Profile 
- Deploy sample application to EKS cluster using Fargate Profile

<img width="1100" height="512" alt="image" src="https://github.com/user-attachments/assets/d926c136-5410-4d45-95e8-3553b2f73bbe" />


## 1️⃣ - Create EKS IAM Role 🪪

<img width="1173" height="512" alt="image" src="https://github.com/user-attachments/assets/482ed581-3884-4879-88a0-dc8b5df159e5" />

In your AWS console, under IAM --> Role, create an AWS service Trusted Entity Type and EKS Cluster Service

<img width="1498" height="586" alt="image" src="https://github.com/user-attachments/assets/74f6a714-ea62-4ad7-a605-1092d0dd3eac" />

Then AWS will attach the corresponding policy to this role, in this case it will be AmazonEKSClusterPolicy which specifies the list of permissions for the role. 

<img width="1047" height="802" alt="image" src="https://github.com/user-attachments/assets/9183595f-f5e0-4041-b2e7-15597481dddc" />

In summary, we are giving the AWS EKS service permission to make changes to our aws service via control plane.

## 2️⃣ - Create VPC with Cloudformation Template for Worker Nodes 🌐

We need to create an new VPC for our new cluster because EKS cluster requires an specific kubernetes network configuration and AWS network configuration to work correctly.

This VPC also will be where our worker nodes will be created and run. 

Worker nodes needs specific firewall configurations for control-place <==> workder node plane communication.

First we will create our VPC stack using CloudFormation, by using the recommended AWS EKS stack. here is the link 

[ AWS EKS VPC-stack link](https://docs.aws.amazon.com/eks/latest/userguide/creating-a-vpc.html)

In this VPC stack will be four subnets:

• Two Public Subnets. Its route table has a direct route (0.0.0.0/0) to an Internet Gateway (IGW). Resources placed here can receive a public IPv4 address on top of their private VPC IP and talk directly to the internet.

• Two Private Subnets. Its route table does not have a direct route to an Internet Gateway. Resources here only have private VPC IPs and cannot be reached directly from the internet.
<img width="854" height="507" alt="image" src="https://github.com/user-attachments/assets/2522cdec-5995-4da4-98b7-4e330d3761cb" />

The control plane will assign the kurbenetes components into their corresponding private or public routed subnets. 

<img width="1130" height="554" alt="image" src="https://github.com/user-attachments/assets/b9277eb6-9847-4850-83a2-8c963b5ee7ef" />

Now we can create our VCP using cloudformation stack by giving it a name, then reviewing the network configuration CDIR blocks.  
You can see many resources created automatically. 
<img width="1266" height="862" alt="image" src="https://github.com/user-attachments/assets/ef627fc6-a1cb-492b-810d-d66fbec83b1e" />

Once our VPC is created make note of the output screen, we will need this information when creating our EKS cluster. We need the security group info, VPC id and subnet IDs
<img width="1136" height="398" alt="image" src="https://github.com/user-attachments/assets/559ac025-0018-45eb-9529-9899e5a96490" />

## 3️⃣ - Create EKS cluster (Control Plane Nodes) :wheel_of_dharma:

First we will create our EKS cluster, and choose custom configuration. Name your cluster and attach the Cluster IAM Role we created earlier. 

<img width="1127" height="658" alt="image" src="https://github.com/user-attachments/assets/2f6b9e24-d1a2-4bf0-b009-927b3f027e66" />

Next we will configure for the cluster to be access via EKS API and config-map:

<img width="556" height="301" alt="image" src="https://github.com/user-attachments/assets/51751a4e-2aaa-40e7-b7c7-4fc2e57350cb" />

Next we need to configure the networking setting, by selecting our new VPC created, as well as the four subnets created using the cloudformation stack template and also the correct corresponding security group for our new VPC. 

<img width="1113" height="536" alt="image" src="https://github.com/user-attachments/assets/032c5b4d-601b-454e-be01-0864cf677d1c" />

Now we need to configure our cluster access via the API-Server in the Control-Plane which will be in the AWS managed VPC. For best practices we will configure Public and Private access.

Private access will allow the control-plane and worker-node plane to be able to communicate between each other internally and the Public access will allow us to be able to reach our cluster via the API-Server in the control plane from our kubectl in our local machine. 

<img width="1375" height="823" alt="image" src="https://github.com/user-attachments/assets/512ae6c3-1ab2-46f0-9d06-b9649d627540" />

<img width="653" height="222" alt="image" src="https://github.com/user-attachments/assets/b864c5b7-a086-4423-9977-0c45de754ce8" />

Optionally you can enable Promethous or CloudWatch for logging from the control plane. 

Next we have default services ADD-ONs enable into our EKS cluster that will help us run the cluster. 

| # | AWS Default ADD-ON services| Description |
| :--- | :--- | :--- |
| **1** | Amazon EKS Pod Identity Agent | Install to use EKS Pod Identity to grant AWS IAM permissions to pods through Kubernetes service accounts.|
| **2** | Amazon VPC CNI | Enable pod networking within your cluster. |
| **3** | Core DNS | Enable service discovery within your cluster. |
| **4** | kube-proxy | Enable service networking within your cluster. |
| **5** | Node Monitoring Agent | Enable automatic detection of node health issues. |
| **6** | External DNS | Install external-dns to control DNS records with Kubernetes resources. |
| **7** | Metrics Server| Install metrics-server to collect cluster-wide resource usage data for autoscaling and monitoring. |

Finally review and create the EKS cluster. 

## 4️⃣ - Connect kubectl to EKS cluster 🔗

Now we can connect to our EKS cluster API server in the control plane via kubectl regardless if we have any workder nodes running yet.

First we need to create a kubeconfig.yaml file for our newly created EKS cluster, assuming you have your AWS CLI connected from your local machine to your AWS via access key created. 

Check the aws configuration to confirm you are in the same region as your eks cluster and then create your kubeconfig by specifying the name of the new EKS cluster

The command aws eks update-kubeconfig --name eks-cluster-test fetches the connection details for your EKS cluster named eks-cluster-test from AWS and writes them into your local Kubernetes configuration file (~/.kube/config).

```bash
$ aws configure list
$ aws eks update-kubeconfig --name eks-cluster-test
```
<img width="858" height="137" alt="image" src="https://github.com/user-attachments/assets/a228b344-d964-424c-a7eb-18d335d3e74d" />

we can check the (~/.kube/config) and see our cluster information

```bash
$ cat ~/.kube/config
```
<img width="506" height="206" alt="image" src="https://github.com/user-attachments/assets/b1a7c60f-b889-41af-aa24-b5db325b29dc" />

Now we can check the information of our EKS cluster, namespaces and the control-plane endpoint address which should match the one in our aws console.

```bash
$ kubectl get nodes
$ kubectl get ns
$ kubectl get cluster-info
```
<img width="808" height="233" alt="image" src="https://github.com/user-attachments/assets/200211d5-60d6-4ea0-bc3e-74a5ef72d13a" />

## 5️⃣ - Create EC2 IAM Role for Node Group 🪪

<img width="601" height="336" alt="image" src="https://github.com/user-attachments/assets/8b501850-374a-4782-a109-3fcf0637ec7a" />

Kubelet is the primary node agent in every POD that will need the EC2 IAM Role for our Node Group to run the necessary processes acting like a manager receiving instructions from the control plane.

Now lets create our EC2 role in our AWS console

<img width="1107" height="745" alt="image" src="https://github.com/user-attachments/assets/16307cdd-d6e9-4031-88d4-22065c5c1633" />

Now add the following policy permission to the role:

| # | Policy | Description |
| :--- | :--- | :--- |
| **1** | AmazonEKSWorkerNodePolicy | grants access to EC2 instances|
| **2** | AmazonEC2ContainerRegistryReadOnly | grants access for the pods to pull image from the AWS Container Registry |
| **3** | Amazon_EKS_CNI_Policy| Grants internal networking privileges |

Name your role and create. 

<img width="1026" height="313" alt="image" src="https://github.com/user-attachments/assets/efe135f3-0d33-420f-8aad-fadd7bcd55f7" />

## 6️⃣ - Create Node Group for Worker Nodes and attach to EKS cluster

Now go to your EKS cluster section, click on your cluster name and under compute, ADD NODE GROUP

and once again give it a name and attach the corresponding eks-node-group-role we created earlier

<img width="967" height="361" alt="image" src="https://github.com/user-attachments/assets/41ca3b7f-1105-45cb-84cf-8c329aca959b" />

next we need to set the compute and scaling parameters for the creation of our EC2 instances

<img width="836" height="445" alt="image" src="https://github.com/user-attachments/assets/ac1b2740-a47d-49f3-ad29-89a70082a7e4" />

now we can set the Auto-Scaling configuration, this will give us a minimum of two instances in our node group at all times. 

<img width="687" height="318" alt="image" src="https://github.com/user-attachments/assets/d09e3ccc-0e6b-407b-beb0-cb34ecbae036" />

everything else in this page can be left as default. 

next we configure the network subnets where our nodes will be launched, then configure the remote access via EC2 Key-pair and you can allow ALL IPs to access your nodes as long as they have the EC2 key pair. 

<img width="921" height="560" alt="image" src="https://github.com/user-attachments/assets/327c6080-b97b-418c-bcfd-9650f183d10e" />

now you can finally CREATE our Node Group, and our Node Group is connected to our EKS cluster, you can check the nodes created from our local machine. 

<img width="751" height="71" alt="image" src="https://github.com/user-attachments/assets/c15bfffb-b012-4031-a43f-0ed4373c8630" />

NOTE: In order to run PODS we need the required components to be installed in the nodes first, and this is achieved automatically when we use NODE GROUP.  

| # | Core components | Description |
| :--- | :--- | :--- |
| **1** | Container runtime  | pulls container images from registries, and manages the actual containers on the EC2 instance's Linux kernel. |
| **2** | kubeproxy | A network proxy that runs on every node (as a DaemonSet Pod in kube-system)|
| **3** | kubectl | the node agent that talks to the EKS control plane and tells the container runtime which containers to start or stop on that specific EC2 worker node |

## 7️⃣ - Configure Cluster Autoscaling for Node-Group worker nodes

• We will now create an Kubernetes add-on component Cluster Autoscaler (CA) and tells your AWS EC2 Auto Scaling Group (node group) to spin up more EC2 worker nodes. 
• The AWS node-group autoscaler group defines the node boundaries but it doesn't actually add or run the nodes in the cluster. 
• So we need the Kubernetes autoscaler to actually do the process of increasing and decreasing the amount of nodes in our Node Group.

Here we see our autoscaling group name, in our Node Group details 

<img width="333" height="92" alt="image" src="https://github.com/user-attachments/assets/7ff4970f-e24b-4e7f-bce4-9db301bbd942" />

:white_check_mark: Create new custom policy ClusterAutoscalerPolicy with specific parameters from the custom-policy.json file. Make note of the permission we have in this policy related to EC2 instances.
we are configuring this policy for our new EKS Service role
<img width="1021" height="588" alt="image" src="https://github.com/user-attachments/assets/96039b1e-5fb6-4502-a189-b3209fbc401f" />

:white_check_mark: Before we create our new role and attach our custom to it. We need to establish trust between our EKS Cluster service and the AWS IAM service.

- we need to do this so our autoscaler pod can authenticate with the aws api and do the autoscaling. 

- First we need to set up OIDC = OpenID Connect  which is a simple identity layer on top of OAuth 2.0
- In our cluster info page, we can get the OpenID connect URL
<img width="340" height="217" alt="image" src="https://github.com/user-attachments/assets/4bb24279-56ff-43af-8ad1-86cd3744f555" />

- We need to use this URL to add a new Identity provider type as OpenID Connect under IAM-->Identity Providers then click ADD-Provider
- The EKS cluster is the identity provider and we will use openID connect to create trust between the pods and AWS API via IAM
- make sure to paste the URL and set the audience which means this Identity Provider validates to AWS
  <img width="1360" height="376" alt="image" src="https://github.com/user-attachments/assets/c5e8e5f7-940e-406d-89dc-3208ceaa8767" />
  
:white_check_mark: now we can create the new role for our kubernetes cluster as a Web Identity since a k8s is a third party service
- AWS classifies kubernetes cluster as a third party identity service since its a external open source service rather than a native AWS IAM identity
  <img width="1124" height="528" alt="image" src="https://github.com/user-attachments/assets/f526810f-f4a4-4b48-8cb6-71c1143c012b" />


  
- Attach the ClusterAutoscalerPolicy then name and create your new role EKSServiceAccountRole
  <img width="1366" height="498" alt="image" src="https://github.com/user-attachments/assets/5541a3e7-b134-4f4d-9ea5-d9345ca11798" />

- Lasting we need to make sure the AWS auto scaling group has the right TAGS, these tags are used for the EKS autoscaler component to community with the AWS Auto Scaling group

- k8s.io/cluster-autoscaler/eks-cluster-test

- k8s.io/cluster-autoscaler/enabled

  <img width="1297" height="536" alt="image" src="https://github.com/user-attachments/assets/df62a32a-5ffa-485b-8ec2-29382baab424" />

:white_check_mark: Deploy Cluster AutoScaler component with the cluster-autoscaler-autodiscover.yaml file.

- Inspect the file and make note of the Kind: Deployment, how many replicas: 1 and the tags under the command section.

- These are the same tags in the AWS autoscaling group

<img width="835" height="138" alt="image" src="https://github.com/user-attachments/assets/53f8f122-7793-44de-8821-13755e475c02" />

- Before we can deploy our Cluster Autoscaler component we need to make some changes to our manifests file.

- First in the serviceaccount section we need to link it to the EKSServiceAccountRole, so our autoscaler component can assume this role.

-  Add the role ARN under annotations.
  <img width="1025" height="254" alt="image" src="https://github.com/user-attachments/assets/af80273c-7b7c-47fb-92aa-46079e2d4a64" />
<img width="642" height="188" alt="image" src="https://github.com/user-attachments/assets/28a1f96d-b2db-4331-a768-e1bff53ef5d3" />

- next under deployment we need add an annotation to prevent the autoscaler from evicting himself from the cluster

<img width="503" height="354" alt="image" src="https://github.com/user-attachments/assets/ead7b6b9-4aae-493d-93d5-286c4f49ea66" />

- then we need to add our cluster name in the deployment under the commands section as well as a couple of more lines:

<img width="836" height="173" alt="image" src="https://github.com/user-attachments/assets/2fc28680-b9c0-47aa-bbba-3918e2278254" />

- then the autoscaler image version needs to match the kubernetes eks version in AWS

- Check cluster version in the eks cluster section
- 
<img width="680" height="231" alt="image" src="https://github.com/user-attachments/assets/aef7fca2-1d65-4c11-aeee-5e9520b1e6f6" />

- we can find the corresponding kubernetes-autoscaler version in the official Githug kubernetes/autoscaler page under tags

- finally define the correct region where you cluster is running in AWS, in my case is us-east-2, we can see those two changes here

<img width="551" height="105" alt="image" src="https://github.com/user-attachments/assets/60c591b4-5230-4abb-8154-f336cc7c8e1e" />

:white_check_mark: Now finally we can deploy our autoscaler component

```bash
$ kubectl apply -f cluster-autoscaler-autodiscover.yaml
```
- then we can check our deployment in the kube-system namespace

<img width="613" height="143" alt="image" src="https://github.com/user-attachments/assets/2d6d999f-a6ec-445f-8fe4-d735f15d438c" />

- now the autoscaler is running in our cluster, we can check the pods and notice all of the extra pod processes running on the work nodes.

```bash
$ kubectl get pod -n kube-sytem
```
- We can also check a detailed output of the cluster-autoscaler pod to see on which node our autoscaler is running and logs are available for inspection as well. 

<img width="1054" height="305" alt="image" src="https://github.com/user-attachments/assets/27d52a33-c8f6-4bfa-a229-7e75670e5256" />

## 8️⃣ - Deploy a sample application to EKS cluster 🖥️

- Now that we have a EKS cluster up and running with worker nodes we can deploy an application pod and service
- we will deploy a simple nginx application that has an UI and we can configure external access via the browser through AWS
- we will set up an external service which will have an cloud native AWS load balancer attached to it for external access

<img width="973" height="628" alt="image" src="https://github.com/user-attachments/assets/acc135ff-10c7-4779-9215-7b5179bd69a0" />

- when we create the nginx and its external service deployment, an load balancer will automatically be created in AWS

  <img width="1034" height="164" alt="image" src="https://github.com/user-attachments/assets/1e70c58b-ac5b-4688-81a7-6af17c0a6358" />

- when we check the details of the service we see the load balancer DNS which is the address we can use to reach our NGINX UI via the browser
- make note this will be an unsecured connection using http port 80 not https port 443
- we can also see our node port 31012 which get forwarded to the service port 80 ----> then to the pod port which is also port 80

  <img width="1512" height="299" alt="image" src="https://github.com/user-attachments/assets/216ff0c8-2ead-4cd5-b91a-45aba75b6c13" />

we can also make note that the load balancer is deployed in the public subnet and our services in the private subnets

<img width="870" height="769" alt="image" src="https://github.com/user-attachments/assets/a6f9d2da-2e63-4030-8c6d-02463bd048c6" />

:white_check_mark: Now we can test our autoscaler in action by increasing the number of nginx deployments

 - first lets change the number of replicas in our nginx deployment from 1 to 20
 - the number of pods increase to 20 and the number of node inscreased to 3 which is the maximum allowed in our AWS autoscaling group

<img width="692" height="467" alt="image" src="https://github.com/user-attachments/assets/939f2870-40e1-452a-ba80-1f8356eeac3b" />

- now if we decrease the number of nginx deployments, then number of nodes will go back down to two

## 9️⃣ - Create Fargate IAM Role 🟠🪪
- we can also create a Fargate Profile in addition to having a Node Group attached to a EKS cluster to host our worker nodes
- first we need to create a Role for the Fargate pods/kubelets to be able to make calls to the AWS IAM
- 
:white_check_mark: Lets create a Role, Trusted web identity = AWS service and EKS Fargate PODS for use case
- make note of the automatic attached policy 

<img width="1103" height="554" alt="image" src="https://github.com/user-attachments/assets/98c93eaf-4359-4d4d-bff4-1a6a1020b275" />

<img width="1016" height="228" alt="image" src="https://github.com/user-attachments/assets/4775642f-a3eb-4d0e-954a-481ce744e363" />

name your role then create

## 🔟 - Create Fargate Profile 🟠👤
- The Fargate Profile works as a selection rule for the creation of a pod. If a pod meets the specific criteria in our fargate profile definition it will be created in Fargate, otherwise it will be created in the Node Group.
<img width="1017" height="506" alt="image" src="https://github.com/user-attachments/assets/c2ae7373-d0d5-45ba-aaad-2149b52ab7ec" />

- make note of the role attached and the private subnets, the fargate pods will be created in the two private subnets in our new VPC even though the pods will be running in a different VPC managed by AWS

<img width="948" height="449" alt="image" src="https://github.com/user-attachments/assets/a3d87d65-0913-4d79-8d5f-75f264aaceee" />

- also we can see the POD selector and tags, which is the way the POD selection will happen once a Pod is created.
- If the pod is in the namespace = DEV and we can also use the tags profile: fargate, that particular pod will be launched inside the Fargate profile

<img width="448" height="440" alt="image" src="https://github.com/user-attachments/assets/1d17c94e-77bf-4b1a-9f99-647f7a1b8bde" />

- Node Group and Fargate can used depending on the use case, stafulsets as databases and pods with daemonSets can be deployed in a Node Group, and stateless apps can be deployed in Fargate

<img width="881" height="300" alt="image" src="https://github.com/user-attachments/assets/b58d03c4-085f-47fb-96ba-4012dcc9b48e" />

## 1️⃣1️⃣  Deploy an example application to EKS cluster using Fargate Profile 🟠 🏗️

- now lets create another Nginx deployment in our Fargate profile, according to the Pod selector rules, which will be the pod being launched in the namespace= Dev with the labels profile=fargate

```bash
$ kubectl create ns dev

$ kubectl apply -f nginx-config.yaml
```
<img width="1045" height="216" alt="image" src="https://github.com/user-attachments/assets/d37d83eb-e4c7-4ea3-a7d9-89d06e8ebba4" />


- Now we see our ngnix-dev pod was created inside the DEV namespace and we see a new Fargate node was created for our pod. 


















