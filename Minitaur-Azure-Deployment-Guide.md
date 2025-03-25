# Overview

* This article guides you through the process of building an Azure cloud operating environment using the Minitaur automation framework. 
* For a more general overview of the Minitaur automation framework, refer to this page: https://github.com/archmangler/minitaur/wiki

**This process involves the following nine steps:**

![image](https://github.com/user-attachments/assets/76f4535b-61d6-49f2-983d-cb6be85102dd)

**By the end of the process you should have:**
 
1. A fully customisable, containerised Jenkins deployer for managing Azure cloud environments with infrastructure-as-code (terraform).
1. A completely customisable, code-defined Azure Cloud environment with the following *initial* architecture:

![image](https://github.com/user-attachments/assets/e7258fdd-cbe4-4e4e-9474-c82389e8ed15)

You can then use this foundation to customise and scale your public cloud design to meet your unique requirements. We have some suggestions in the last section of this document you could explore.

# The Minitaur Azure Cloud deployment process

## 1. Fork or clone and add the repository to your own GitHub space.

* Make the code your own: Either fork the `minitaur` repo or copy it to your private github space. 
* Note: Make the repository private for security (in case you commit sensitive details to the repo).

![image](https://github.com/user-attachments/assets/6b0e9397-4609-49e3-b539-28696432ed3c)

* Now that you're operating on your own, secured copy of the code, let's get the deployer up and running:

## 2. Customise the deployer details with the new repository location

* Update the deployer kubernetes configuration to use your new copy of the code.

* Set the github namespace and repo name to point to the repo you're using for minitaur, in `deployer.yaml`:

```
.
.
.
        - name: ORG_REPO_SPACE
          value: "your github namespace here" #change to the "namespace" part of your github repo url.
        - name: GIT_REPO
          value: "name of your repo here" #change to the repo name you cloned the code to
.
.
.
```

* You'll need to add your base64 github repo credentials as a secret in `deployer.yaml`. Edit the existing example in `deployer.yaml` as indicated below

```
---
apiVersion: v1
kind: Secret
metadata:
  name: github-credentials
  namespace: minitaur
type: Opaque
data:
  username: "Add your base64 encoded github username here" #change to your github base64-encoded username
  token: "add your base64 encoded github token here" #change to your github base64-encoded password
```

**Note**: DO NOT COMMIT your github credentials to to github in this file! Rather remove the credentials before committing.

## 3. Run Rancher Desktop for a Kubernetes environment

* Use Rancher Desktop on your local computer to run the Jenkins deployer as a kubernetes deployment. 
* **Alternative**: You could use Docker Desktop or any other method you're comfortable with, but we recommend Rancher for best user experience.

## 4. Deploy the Minitaur Jenkins deployer

* Using the kubernetes deployement manifest, run the deployer on kubernetes using this script:

```
#replace with your repo URL!
git clone git@github.com:viablecloud/minitaur.git

#enter the deployer sources directory
cd ./deployer/

#deploy the deployer!
./deploy.sh
```

* Note that in rancher desktop you will have to configure port forwarding to make the minitaur jenkins service available via your browser: 

![image](https://github.com/user-attachments/assets/8042d6cc-0212-4167-a3c4-867ee00e3b1a)

* Once the Jenkins deployer is visible in Rancher Desktop, you're ready to use the deployer.

* [OPTIONAL] Check the deployer logs to see if all is well:

```
#make sure `kubectl` is using your local rancher desktop kubeconf!

kubectl logs `kubectl get pods -n minitaur| awk -s '{print $1}'| egrep -v NAME` -n minitaur | tail 
       
2025-03-23 05:19:17.940+0000 [id=30]    INFO    jenkins.model.Jenkins#<init>: Took 0ms for item listener org.jenkinsci.plugins.workflow.flow.FlowExecutionList$ItemListenerImpl startup
2025-03-23 05:19:17.941+0000 [id=30]    INFO    jenkins.model.Jenkins#<init>: Took 0ms for item listener org.jenkinsci.plugins.workflow.libs.SCMBasedRetriever$WorkspaceListener startup
2025-03-23 05:19:17.941+0000 [id=30]    INFO    jenkins.model.Jenkins#<init>: Took 0ms for item listener hudson.model.Job$LastItemListener startup
2025-03-23 05:19:17.941+0000 [id=30]    INFO    jenkins.model.Jenkins#<init>: Took 12334ms for complete Jenkins startup
2025-03-23 05:19:17.942+0000 [id=30]    INFO    hudson.lifecycle.Lifecycle#onReady: Jenkins is fully up and running
2025-03-23 05:19:26.185+0000 [id=55]    INFO    h.m.DownloadService$Downloadable#load: Obtained the updated data file for hudson.tasks.Maven.MavenInstaller
2025-03-23 05:19:28.304+0000 [id=55]    INFO    h.m.DownloadService$Downloadable#load: Obtained the updated data file for hudson.tasks.Ant.AntInstaller
2025-03-23 05:19:30.856+0000 [id=55]    INFO    h.m.DownloadService$Downloadable#load: Obtained the updated data file for hudson.plugins.gradle.GradleInstaller
2025-03-23 05:19:33.697+0000 [id=55]    INFO    h.m.DownloadService$Downloadable#load: Obtained the updated data file for hudson.tools.JDKInstaller
2025-03-23 05:19:33.710+0000 [id=55]    INFO    hudson.util.Retrier#start: Performed the action check updates server successfully at the attempt #1
```

## 5. Login and review the deployment pipelines

* Login to the Jenkins deployer UI on localhost, with port forwarded port as configured in Rancher Desktop
* Ensure the pipelines are present:

![image](https://github.com/user-attachments/assets/cfa65acb-d9d2-4377-88e0-53a3fc5e1c26)

## 6. Configure Terraform for your Azure Tenant Subscription

* You now need to add the basic configuration to point the deployer to your Azure Cloud Tenant and target subscription.
* This is initially done using a simple flat text configuration file that allows you to configure your deployment using a simple key=value file (`lz000.conf`).

```
TENANT_ID=your-azure-tenant-id
TENANT_ORGANISATION_NAME=vc
TENANT_ORGANISATION_SHORT=vc
MANAGEMENT_SUBSCRIPTION_ID=your-target-azure-subscription-id
DEPLOYMENT_LOCATION_SHORT=ea
TENANT_DEPLOY_INDEX=000
CURRENT_BRANCH=main
TENANT_ENVIRONMENT_DOMAIN=nprd
PRIMARY_LOCATION=eastasia
APP_OWNER=minitaur
APP_OWNER_EMAIL=tgw@viablecloud.io
COST_CENTER=randd
EXPRESSROUTE_BGP_SHARED_KEY=yourUniqueAzureBGPKey
AUTHORISED_DEPLOYERS="your-deployer-worksatation-public-address"
ApplicationProjectName=lz000
deployIndex=000
DeploymentEnvironment=dev
AzureSubscription=your-target-azure-subscription-id
ParentManagementGroup=vc-dev
VNETIPaddressrange=10.216.32.0/20
SpokeBGPCommunityString=12076:20211
AllowedDestinationAddressRanges=0.0.0.0/0
AllowedSourceAddressRanges=0.0.0.0/0
ApplicationOwner=you@yourcompany.com
PrivateDNSZoneNamespaces=n/a
gateway_subnet_address_prefix=10.216.32.0/24
firewall_subnet_address_prefix=10.216.33.0/24
mgmt_subnet_address_prefix=10.216.34.0/24
dmz_subnet_address_prefix=10.216.35.0/24
subnet0_subnet_address_prefix=10.216.36.0/24
subnet1_subnet_address_prefix=10.216.37.0/24
app_landing_zone_private_dns_zone=null
```

* Most of the parameters can be left alone as "tested known good" but the following must be modified according to your Azure tenant details, i.e, these eleven parameters:

```
TENANT_ID=your-azure-tenant-id
TENANT_ORGANISATION_NAME=vc
TENANT_ORGANISATION_SHORT=vc
MANAGEMENT_SUBSCRIPTION_ID=your-target-azure-subscription-id
DEPLOYMENT_LOCATION_SHORT=ea
PRIMARY_LOCATION=eastasia
APP_OWNER=minitaur
APP_OWNER_EMAIL=you@yourdomain.com
AUTHORISED_DEPLOYERS="your-deployer-worksatation-public-address"
AzureSubscription=your-target-azure-subscription-id
ParentManagementGroup=vc-dev
```

## 7. Login to Jenkins and run the bootstrap pipeline (create remote state storage)

* Login to the Jenkins deployer running on your local computer and browse to the bootstrap pipeline.

![image](https://github.com/user-attachments/assets/be0ac2ad-895e-42ed-b542-5846a094e533)

* This will deploy the initial storage account used to maintain the Terraform infrastructure state.

![image](https://github.com/user-attachments/assets/d8d57143-509a-4037-8135-730089b8dbc1)

**Note**: The code to create the terraform state storage is in `./minitaur/bootstrap/`

* You will be prompted twice to verify the details of your github repo, the defaults you added in `deployer.yaml` should appear:
![image](https://github.com/user-attachments/assets/74aced19-6fe7-485c-bfa0-a0b9e377ca65)

* You'll then be prompted to login to Azure cloud using your existing Azure Portal credentials:

![image](https://github.com/user-attachments/assets/c96607e7-b81f-43bd-b867-b534ab51a685)

* Once the bootstrap pipeline has completed successfully you should have a state storage account in the Azure portal:

![image](https://github.com/user-attachments/assets/786674fc-2b41-4fd4-9f3a-2bdb172a46d9)

* **Note**: *The rest of the Minitaur codebase is configured to use this bootstrap storage by convention*

* The state storage has been secured against public access. However access from the workstation you're deploying from has been allowed to continue the deployment. Check the storage account in the Azure Portal for further details.

## 8. Run the deployment pipeline and review the infrastructure 

* Once the bootstrap pipeline has been run and the state storage is ready you can now deploy the entire infrastructure defined in the minitaur repository.
* **Recommendation:** Initially, just deploy the infrastructure already defined in the "known good" terraform code. Once the deployment has successfully completed, incrementally add or remove infrastructure you want.
* First run the test pipeline:

![image](https://github.com/user-attachments/assets/30d0e1fa-b556-4c79-8203-02b456e939b6)

* Note: You would have been prompted to login again using the Azure `devicelogin` method:

![image](https://github.com/user-attachments/assets/64c4ebd2-243c-4de1-b3f1-9e3546366097)

* Once the test pipeline finished successfully as shown in the above picture, run the actual "apply" pipeline which performs an actual terraform apply.

![image](https://github.com/user-attachments/assets/b82cbb09-e897-41ce-b44a-533dacc2b2b9)

**Notes:**

* You will be prompted twice to login to the Azure Tenant: One to login to Azure and another prompt to login to the AKS cluster that will be deployed.
* You might have to re-run the pipeline at least twice. This is because some dependent pieces of Azure infrastructure are sometimes slow in provisioning.

**Once the pipeline completes successfully, check the deployed infrastructure in the Azure Portal, e.g the AKS cluster:**

![image](https://github.com/user-attachments/assets/e756f54f-d6e2-4888-b6aa-4a5987d5bed5)

## 9. [OPTIONAL] Run the tear down (destroy) pipelines to remove all infrastructure

* To remove all the infrastructure Minitaur deployed to your Azure subscription
* **WARNING** The running the "destroy" pipeline will destroy all resources in the subscription. You can customise this behaviour by adding the resource groups you want to keep in the file ./destroy-all/exclude.txt

**First run the destroy test pipeline to get an idea of what will be destroyed**

![image](https://github.com/user-attachments/assets/57aea02f-8f51-43ab-bc21-2365ca6f5bf5)

* This will give you a complete listing of what the pipeline will destroy in your tenant:

![image](https://github.com/user-attachments/assets/81a2bce0-4625-459d-951c-c2184f9855c9)

**Then run the destroy pipeline to delete all resources**

![image](https://github.com/user-attachments/assets/1ce6ad5c-4d1a-4da6-9223-1968098d7d28)

* This will ensure you have a clean subscription for if you decide to re-deploy using minitaur deployer again.

**Notes:** 

* It can take quite some time to delete all the resources as can be seen in the above destroy stage. 
* Because of dependencies between pieces of infrastructure not all the infrastructure can be deleted during a single run of the pipeline. 
* Therefore up to 4 runs of the pipeline may be required to completely remove all resources from the subscription.

## Next steps: Operationalising your Azure Cloud Environment

* Review the terraform code in the base directory and understand the configuration.
* Try adding useful infrastructure for your environment based on the example of the existing terraform code.
* Stay posted to this wiki as we'll add ongoing examples of managing Azure Cloud via the Minitaur automation framework
* Customise and rebuild the Jenkins dockerised deployer, storing it in your own image registry (Docker Hub,Azure ACR or Quay.io)

# A Potential Development Roadmap

Once you've established this "known good" starting point for getting your applications running in the cloud quickly, it's time to mature this design for enterprise applications. Here are some of your options:

## Direction 1: Technical Improvements

1. **Enhance CI/CD**: Using the Dockerfile and CASC configuration for the deployer, enhance the deployer to include more advanced CI/CD pipelines and integrations with things like Hashicorp Vault secrets management, SOPS, Static Code analysis for DevSecOps etc.
1. **Enhance Security**: Use Azure Policy as Code to add compliance policies to the codebase. This will allow you to enforce standards and security compliance to the Azure subscription and/or tenant.

## Direction 2: Architecture Evolution

1. **Enhanced Networking**: Scale your network size using a hub-and-spoke topology or Azure's SD-WAN to isolate each application to its own dedicated network. Implement an enterprise Azure Firewall (AFW) for advanced ingress/egress firewalling. Implement Hybrid networking by using Azure ExpressRoute to connect your Azure Cloud to your on-premise corporate network.
1. **Audit Compliance**: Implement full compliance and enhanced security using the Azure "Landing Zone" concept to meet specialised standards like PCI-DSS, GDPR etc.
1. **Cloud Cost Optimization**: Implement automated FinOps to ensure cloud costs are continuously optimised
1. **Self-Service/Developer Experience**: Implement self-service cloud resource provisioning for your application teams
1. **Enterprise Scaling**: Implement Multi-Tenant, Multi-Subscription Landing zones to support multiple business organisations and business department

# Troubleshooting Common Errors

* No technological system in existence today operates flawlessly without errors in perpetuity. Minitaur is no exception.
* However, the variety, complexity and impact of failures can be reduced by keeping careful track of common errors and their solutions.
* This section provides an ongoing catalog of common pipeline failures and ways to resolve them.

## Issue 0001: GitHub pipeline repository write permission failures

### Problem

* The Jenkins pipeline fails due to a permissions issue writing to the github repo

![image](https://github.com/user-attachments/assets/56eceda4-a625-4aab-99db-c9be53f23d88)

### Explanation

* Granular Permissions for your token are not sufficient for git to checkout both the data in the repository and the metadata required.

### Solution

* you need to ensure the token you're using for github access has permissions to list and write metadata in the github repo:

![image](https://github.com/user-attachments/assets/410959aa-7bb9-4dbb-b924-4b7ba9d90132)


## Issue 0002

### Problem
### Explanation
### Solution

