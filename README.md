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
- Create Fargate IAM Role for EKS cluster

## 1 - Create EKS IAM Role

<img width="1173" height="512" alt="image" src="https://github.com/user-attachments/assets/482ed581-3884-4879-88a0-dc8b5df159e5" />

In your AWS console, under IAM --> Role, create an AWS service Trusted Entity Type and EKS Cluster Service

<img width="1498" height="586" alt="image" src="https://github.com/user-attachments/assets/74f6a714-ea62-4ad7-a605-1092d0dd3eac" />

Then AWS will attach the corresponding policy to this role, in this case it will be AmazonEKSClusterPolicy which specifies the list of permissions for the role. 

<img width="1047" height="802" alt="image" src="https://github.com/user-attachments/assets/9183595f-f5e0-4041-b2e7-15597481dddc" />

In summary, we are giving the AWS EKS service permission to make changes to our aws service via control plane.

## 2 - Create VPC with Cloudformation Template for Worker Nodes

We need to create an new VPC four cluster because EKS cluster requires an specific kubernetes network configuration and AWS network configuration to work correctly.

This VPC also will be where our worker nodes will be created and run. 

Worker nodes needs specific firewall configurations for control-place <==> workder node plane communication.

First we will create our VPC stack using CloudFormation, by using the recommended AWS EKS stack. here is the link 

[ AWS EKS VPC-stack link](https://docs.aws.amazon.com/eks/latest/userguide/creating-a-vpc.html)




