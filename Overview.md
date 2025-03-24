# The Minitaur Project: Streamlined Cloud Infrastructure for Startups

**Minitaur offers a straightforward, resilient solution for automating startup infrastructure on the Azure public cloud.**

* Minitaur provides startups with a fast, secure method to initiate cloud automation on Azure.
* Minitaur's infrastructure code and ci/cd automation tool is highly customisable and built with familiar technologies like Terraform, Jenkins, BASH and the Azure Cloud API
* It deploys a cloud foundation environment to a single subscription at a time to support Microsoft's Free Startup Credits option.
* It delivers a comprehensive cloud environment to securely host applications, coupled with a tested CI/CD tool for deployment.

![image](https://github.com/user-attachments/assets/0a41486e-44a0-4a0a-87c4-5d56c4e9c183)

**Description**

1. A "hub" VNET provides hosting for cloud VMs for application or utilities (e.g jumphosts)
1. A "spoke" VNET hosts a Kubernetes cluster, shared Storage for pods, Azure keyvault for secrets management
1. A separate secure storage account reachable to applications in the "hub" VNET and another dedicated to the containerised applications
1. An application gateway attached to the hub VNET provides inbound internet access to applications running on Cloud VMs in the hub VNET.
1. The same application gateway can also provide controlled internet access to pods running on the AKS Cluster in the "spoke" VNET.
1. A second application gateway is used as an ingress controller for the AKS cluster. It may be used directly (less secure) or disabled in favour of an alternative ingress (recommended).
1. An Azure Bastion Service provides secure access to Cloud VMs
1. An Azure Container Registry for your custom docker images and ci/cd artifacts

## 1. Overview

This codebase offers:

* **Curated Infrastructure-as-Code** for quick cloud launch of a foundational Azure Cloud environment: Clone this repo and run the deployer: https://github.com/viablecloud/minitaur
* **Flexible Cloud architecture** tailored for agile startups: The architecture is flexible and can be modified to your needs
* Emphasizes **"Ready to Use" Infrastructure**, Architecture as Code, Immutable Infrastructure, CI/CD, and robust cloud security.
* Prioritizes automation, reliability, ease of use, and cost efficiency.
* **DevOps Focused**: Developed with DevSecOps in mind.
* **Regular updates** and bug fixes available through our issues forum: [GitHub Minitaur Issues](https://github.com/viablecloud/minitaur/issues).
* Includes best-effort support for code fixes.
* **Familiar Technology Stack**: Jenkins, Terraform, BASH, Docker, Kubernetes, Git, Azure CLI.

## 2. About The Minitaur Project

**Minitaur consists of three core components:**

1. A Terraform code base for a complete Azure Cloud architecture tailored for startups.
2. A deployment automation solution for deploying code to your Azure tenant.
3. A continuous support service for users, providing ongoing improvements and updates.

We continually improve the codebase based on customer feedback while sharing benefits with the open-source community. Regularly fork the repository for updates.

Report issues at: [GitHub Minitaur Issues](https://github.com/viablecloud/minitaur/issues)

## 3. Cloud Architecture as Code

* "Architecture as Code" means translating a complete cloud architecture into a deployable codebase. Infrastructure code should reflect your architectural design.
* Minitaur implements this by expressing a full cloud design through "Infrastructure as Code" using Terraform, as pictured in the following enterprise architecture diagram:

![image](https://github.com/user-attachments/assets/e918a329-2000-4ecd-b65f-b94e7e3d2de2)

**Description:**

**Network Tier**:
1. A "hub" VNET is hosting Cloud VMs for application or utilities (e.g jumphosts)
1. A "spoke" VNET hosts a Kubernetes cluster, Storage, Azure keyvault
1. An application gateway attached to the hub VNET provides inbound internet access to applications running on Cloud VMs in the hub VNET.
1. The same application gateway can also provide controlled internet access to pods running on the AKS Cluster in the "spoke" VNET.
1. A second application gateway is used as an ingress controller for the AKS cluster. It may be used directly (less secure) or disabled in favour of an alternative ingress (recommended).

**Storage Tier**:
1. A storage account reachable to VM-based applications in the "hub" VNET
1. A storage account reachable to Kubernetes based applications in the spoke VNET

**Management Tier**:
1. An Azure Bastion Service provides secure access to Cloud VMs

**Compute Tier**
* A Managed Kubernetes Cluster (AKS), integrated with ingress, storage, networking and application gateway
* Optional cloud VMs

**Management Tier**
* An Azure Bastion service providing access via the Azure Cloud Portal to individual cloud VMs in both VNETs.

## 4. What's Included?

Minitaur's Terraform code base deploys these components to Azure:

1. **Private DNS Management**
* By default, minitaur deploys a single private internal DNS zone which you may use to create private DNS entries to be resolved inside your cloud environment
* You could create your own by simply copying the example terraform
* For Public DNS (DNS resolvable on the public internet) you will have to use an external DNS provider (e.g Godaddy) or use Azure's Public DNS zone solution (which you can manage using Terraform as well) - however, this will require you to purchase an external public DNS zone and XFER it to Azure. 

2. **RBAC and Identity/Access Management**
* Manages user invites to your Azure tenant fully in terraform code.
* Manages service principle and managed identity creation, with RBAC permissions 
3. **Application Containerization (Kubernetes/AKS/ACR):**
* Kubernetes cluster with Azure Application Gateway and sample applications accessible via HTTP/HTTPS.
* Azure Container Registry for secure and private Docker image hosting.
4. **Hub and Spoke Networking:**
* A hub VNET for centralized networking.
* A spoke VNET for isolating specialized applications.
5. **Storage:**
* Azure storage account for blobs, files, queues, and tables.
6. **Virtual Machine Server (with Docker):**
* VM examples, including a Docker-hosting virtual machine with internet access via an application gateway.
7. **Internet Access Networking (Azure Application Gateway):**
* Application gateway for internet access to VM-hosted applications.
* Kubernetes Ingress Application Gateway for exposing Kubernetes apps to the internet.
8. **Secrets Management/Vault:**
* Azure Keyvault allows to generate, store and manage (rotate, delete) encryption passwords, keys, secrets and certificates programmatically.
* Azure Keyvault is included and integrated for use by the AKS cluster. This means your kubernetes applications can securely store and retrieve secrets from the keyvault using automated processes.
* Azure Keyvault provides a low-cost, automation-first, standards compliant and robust alternative to solutions like Hashicorp Vault and CyberArk.
9. **Azure Bastion: Secure Bastion Access to Cloud:**
* Azure Bastion is deployed to allow secure access via the Azure portal to Cloud VMs. This avoids risky access via SSH directly over the public internet.

## 5. How to Deploy? The Minitaur Deployment Model

A containerised Jenkins deployer is used to build the Azure architecture. The key decision you have to make is whether to run it from a local computer (e.g your home/corporate laptop) or an informal "bootstrap" cloud environment you've pre-built.

## 5. Using the Cloud Environment

* Once deployed, the architecture allows for application deployment using your usual DevOps tools (CI/CD etc) and according to your in-house defined cloud operating procedures. Regardless, you now have a solid cloud foundation to build further onto.

**You could follow this popular cloud journey:**

1.  Deploy a ci/cd solution for your applications on a cloud VM, Kubernetes (AKS) or using Azure DevOps Pipelines using the Azure Portal.
1.  Begin to deploy your applications using ci/cd to either Kubernetes, a cloud VM, or using Azure's serverless PaaS solutions.
1.  Start expanding your cloud infrastructure by including more VNETs to host new applications
1.  Integrate your Azure Cloud Active directory with your on-premise "corporate" active directory to unify Identity Management. 
1.  Build a Data Lake solutions, AI/M.L and analytics solutions etc ...
1.  Further secure your cloud environment by adding Azure Firewalls, stricter Network Security Group rules and enabling Microsoft Defender for Azure. For example, for strict compliance requirements like isolation between networks, you could include an Azure firewall between the hub and spoke networks to protect sensitive applications in the scope:

<img width="342" alt="image" src="https://github.com/user-attachments/assets/eec981f8-4db7-4d98-858e-7dab952bb447" />

## 6. High-Level Cloud Deployment Workflow

![image](https://github.com/user-attachments/assets/1418c4dc-e329-4cba-9c6e-2f4f86c8cd04)

**A brief summary of the workflow:**

1. Clone the Minitaur repo to your local computer (git clone git@github.com:viablecloud/minitaur.git)
1. Either "fork" the Minitaur repo or copy the contents to a new repo in your own GitHub Account
1. Build the Minitaur Jenkins deployer using Docker
1. Configure the deployer with your GitHub repo access credentials and your repo address
1. Install Rancher Desktop or Docker Desktop to run the Jenkins deployer
1. Login to the Jenkins deployer and run the test/validation pipeline
1. Run the Terraform State Bootstrap Pipeline
1. Run the deployment test pipeline
1. Run the final deployment pipeline
1. Login to your Azure subscription and review infrastructure
1. Identify and remove unused resources
1. Deploy a new test resource (e.g VM and an ACS instance)
1. Deploy a CI/CD solution for Kubernetes
1. Deploy an application to Kubernetes (AKS)

## 7. Deploying your Azure Cloud Environment with Minitaur

* This basically boils down to using at most three Jenkins pipelines to a) initialise, b) test and c) deploy the codebase in the most reliable way possible:

![image](https://github.com/user-attachments/assets/f2dc46ff-53ff-4a93-baeb-56afc74dc1e8)

(Some additional utility pipelines are included to help manage the infrastructure)

**Customising the Code Base to your Needs**

* Review the architecture diagram and terraform code to see if it suits your needs.
* The code is fully customizable; adjust it as necessary: Use a GitOps approach to commit, PR review and merge to main, then deploy using the Minitaur Jenkins Deployer.
* Use a "cut, paste, and deploy" approach to quickly modify the code-base. Review Terraform examples in the codebase, adapt them, and run the Minitaur deployment pipelines. 
* Make small, incremental modifications to the Terraform code when deploying cloud infrastructure, this makes it simpler to troubleshoot resolve cloud deployment errors. (You're welcome to submit deployment issues to: https://github.com/viablecloud/minitaur/issues)

### A Note on Cost Management

* Cloud costs have a tendency to spin out of control quickly if not kept under tight control.
* We recommend you carefully review each resource created by the Minitaur deployer and remove (comment out from the codebase) those components you're not immediately using.
* Adopt a FinOps practice to keep your cloud costs under control going forward (see FinOps.org for a high level overview of FinOps principles: https://www.finops.org/framework/). 

## 8. Why Minitaur?

* Startups and small businesses need fast, efficient cloud deployment tools to bring their applications to market quickly.
* Minitaur offers a well-tested "cloud infrastructure foundation" to help you go to market quickly.
* It provides a complete, documented "as code" implementation and deployment toolset, with long-term support and community assistance.

**Footnote:**
The project initially intended to be called "minotaur" (a reference to the mythical Minotaur and Labyrinth of Crete) due to its complex codebase, but after simplification, it evolved into "mini" + "taur."

# Where to go from here? A Development Roadmap

* This deployment only supports a single Azure subscription. It should be sufficient for a fast-moving startup wanting to develop and host their core application in a robust, cost-effective environment.
* However, medium and even small enterprises require multiple subscriptions to be supported, and perhaps multiple Azure tenants.
* A good next step would be to expand the Minitaur codebase to support multiple subscriptions in the same tenant, thereby providing isolation for compliance and risk mitigation.
* The Azure Cloud Environment that Minitaur provides is a simplified version of the Multi-Tenant, Multi-Subscription "Landing Zone" concept recommended by Microsoft for Azure Cloud Adoption ("CAF" https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/administer).
* The best way to scale up your current Minitaur deployment to "enterprise" level would be to develop the features recommended by the Microsoft CAF guidance.
* Feel free to contact us for solutions in this area at https://viablecloud.io/

# Release History

* `v1.0.0`: March 18, 2025 (Derived from the Enterprise Landing Zone Atlantis Project)
