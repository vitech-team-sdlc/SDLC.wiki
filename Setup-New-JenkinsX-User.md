This document describes how to connect new user to existing K8S and JenkinsX cluster on AWS and Google Cloud.
# Setup cluster connection
## AWS
### Prerequisites
* AWS username / password to `vitech-nick` account
* AWS access key / secret key to connect using CLI
* installed `aws`, `kubectl`, `jx` CLI locally

### Setup AWS connection

Configure AWS profile

```
~$ aws configure --profile sdlc
AWS Access Key ID [None]: <ACCESS KEY>
AWS Secret Access Key [None]: <SECRET KEY>
Default region name [None]: eu-central-1
Default output format [None]: json
```

Test connection to AWS

`aws ec2 describe-instances --profile sdlc`

### Setup K8S connection

###### This part should be done by AWS K8S cluster admin

Ask AWS K8S cluster admin to add your user to K8S AWS auth config map

* open K8S AWS auth config map for edit

`kubectl edit configmap aws-auth -n kube-system`

* add new user to `mapUsers` property, for example

```
mapUsers: |
  - userarn: arn:aws:iam::666640997034:user/oleh.kovaliuk
    username: oleh.kovaliuk
    groups:
      - system:masters
```

###### This part should be done by user, who wants to connect to cluster

Add AWS EKS cluster to local K8S configuration

`aws eks --region eu-central-1 update-kubeconfig --name <CLUSTER_NAME>`

Test connection to K8S cluster

`kubectl get svc`
## Google Cloud
### Login into Google Cloud
Run `gcloud auth login` command and in opened browser window make authentication into google account with access to desired cluster
### Add cluster
Run `gcloud container clusters get-credentials --zone=<CLUSTER_ZONE> <CLUSTER_NAME>` with correct cluster zone and name specified

# Setup JenkinsX connection

Select AWS K8S cluster as JenkinsX context

`jx context`

Select `jx` team

`jx team`

Verify JenkinsX is configured and your can see list of applications

`jx get applications`