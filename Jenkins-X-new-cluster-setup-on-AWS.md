1. `jx create cluster eks --skip-installation --cluster-name="clustername"`  
* `--skip-installation` flags used so installation can be performed during boot phase
* Currently cluster should be created with Kubernetes version 1.15 or lower 
2. Open empty folder where configuration files for your cluster will be cloned
3. `jx boot`
> Do you want to clone the Jenkins X Boot Git repository? [? for help] - YES
4. Boot stops with error: error: : `unable to parse <cluster url> as <project id>_<zone>_<cluster name>`
5. Open newly created directory **jenkins-x-boot-config**
6. Oped for edit file **jx-requirements.yml**
7. Change property `cluster.provider` from **gke** to **eks**
8. Replayse `vault` property with:
```
vault:
  aws:
    autoCreate: true
    iamUserName: vault-user
```
* where `vault-user` is name of user created in AWS
9. Run `jx boot` inside **jenkins-x-boot-config** directory
> ? Do you want to jx boot the oicluster cluster? - YES  

> Git Owner name for environment repositories - owner of jx configuration repository

> Comma-separated git provider usernames of approvers for development environment repository - list of git users which will allowed to perform pull request approve 

> WARNING: TLS is not enabled so your webhooks will be called using HTTP. This means your webhook secret will be sent to your cluster in the clear. See https://jenkins-x.io/docs/getting-started/setup/boot/#ingress for more information  
? Do you wish to continue? - YES  

> ? Would you like to upgrade to the jx version? - NO  

> Jenkins X Admin Username - admin  

> Jenkins X Admin Password - set password  

> Pipeline bot Git username - name which will be displayed for jx GIT operations

> Pipeline bot Git email address - email of GIT user will be used for jx operations

> Pipeline bot Git token - GIT token (? - can be used to create link to generate token with all required permissions)

> HMAC token, used to validate incoming webhooks. Press enter to use the generated token - press enter

> Do you want to configure non default Docker Registry? - NO
* In case of timeout errors rerun `jx boot` in **jenkins-x-boot-config** directory