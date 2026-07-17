<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Launch a Kubernetes Cluster

**Project Link:** [View Project](http://nextwork.ai/projects/aws-compute-eks1)

**Author:** Aditya Paswan  
**Email:** paswan.adi619@gmail.com

---

## Launch a Kubernetes Cluster

![Image](http://nextwork.ai/curious_indigo_playful_albatross/uploads/aws-compute-eks1_e5f6g7h8)

---

## Introducing Today's Project!

In this project, I will be launching kurbanates cluseter  because for learning purpose and why people use love it.

### What is Amazon EKS?

### One thing I didn't expect

### This project took me...

---

## What is Kubernetes?

Kubernetes is  container orchestration Companies and developers use Kubernetes to scale as per the demand without going manually through individual container. 

I used eksctl to create the cluster in the terminal The create cluster command I ran defined name, node group, minimum and maximum nodes and the vesion of the kubernetes which was 1.31

I initially ran into two errors while using eksctl. The first one was because of the aws eksctl was not installed which is the tool to manage the kebernetes The second one was because our ec2 instance does not have the permission to setup the cluster

![Image](http://nextwork.ai/curious_indigo_playful_albatross/uploads/aws-compute-eks1_ff9bfc221)

---

## eksctl and CloudFormation

CloudFormation helped create my EKS cluster, when we give command to the eksctl to create the cluster it prepares the templates and give cloudformation to actually create. 
It created VPC resources because kubernetes requires a dedicated, isolated network to allow control plane and worker nodes to communicate without exposing to the internet.

There was also a second CloudFormation stack for node gorup. The firt was the stack which is the control plane, the stack 2 which was the node group. The difference between a cluster and node group is that, cluster is the environment where the nodes group run inside it

![Image](http://nextwork.ai/curious_indigo_playful_albatross/uploads/aws-compute-eks1_w3e4r5t6)

---

## The EKS console

I had to create an IAM access entry in order to access cluster compute An access entry is like secure handshake that bridges AWS and kubernetes I set it up by AWS IAM.

It took 20 min to create my cluster. Since I'll create this cluster again in the next project of this series.

![Image](http://nextwork.ai/curious_indigo_playful_albatross/uploads/aws-compute-eks1_e5f6g7h8)

---

## EXTRA: Deleting nodes

Did you know you can find your EKS cluster's nodes in Amazon EC2? No,This is because the cloud platforms used differnet name while the kubernetes has the standaerd and generic name which is node

Desired size means target number of active worker nodes that we want running. Mininum and maximum sizes are helpful for autoscaling feature of it, when the traffic is low it goes to minimum size while during the peak traffic autoscale to maximum noded we have decided which was 3 nodes (instances) in the project.

When I deleted my EC2 instances the instance keep generating by themselves 

![Image](http://nextwork.ai/curious_indigo_playful_albatross/uploads/aws-compute-eks1_q7r8s9t0)

---

---
