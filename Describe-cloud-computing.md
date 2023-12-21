## Define cloud computing
video: https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/3-what-cloud-compute
Someone else's computer, in this case Microsoft 
ability to rent computing resources on demand

Azure portal:
https://portal.azure.com/#home


## Describe the shared responsibility model

On Premises - you are responsible for everything , right from entrance of your security room to entrance of server room. Servers patching ,cooling and maintenance. 

Diagram showing the responsibilities of the shared responsibility model.

You’ll always be responsible for:
![image](https://github.com/devopsashwin/Azure/assets/130672437/41fd86fc-0cdf-4107-929d-85c367665225)


* The information and data stored in the cloud
* Devices that are allowed to connect to your cloud (cell phones, computers, and so on)
* The accounts and identities of the people, services, and devices within your organization

The cloud provider is always responsible for:

* The physical **datacenter**
* The physical **network**
* The physical **hosts**

Your service model will determine responsibility for things like:

* Operating systems
* Network controls
* Applications
* Identity and infrastructure


## Define cloud models, including public, private, and hybrid

https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/5-define-cloud-models

**Private cloud**
Let’s start with a private cloud. A private cloud is, in some ways, the natural evolution from a corporate datacenter. It’s a cloud (delivering IT services over the internet) that’s used by a single entity. Private cloud provides much greater control for the company and its IT department. However, it also comes with greater cost and fewer of the benefits of a public cloud deployment. Finally, a private cloud may be hosted from your on site datacenter. It may also be hosted in a dedicated datacenter offsite, potentially even by a third party that has dedicated that datacenter to your company.

**Public cloud**
A public cloud is built, controlled, and maintained by a third-party cloud provider. With a public cloud, anyone that wants to purchase cloud services can access and use resources. The general public availability is a key difference between public and private clouds.

**Hybrid cloud**
A hybrid cloud is a computing environment that uses both public and private clouds in an inter-connected environment. A hybrid cloud environment can be used to allow a private cloud to surge for increased, temporary demand by deploying public cloud resources. Hybrid cloud can be used to provide an extra layer of security. For example, users can flexibly choose which services to keep in public cloud and which to deploy to their private cloud infrastructure.

**Multi-cloud**
A fourth, and increasingly likely scenario is a multi-cloud scenario. In a multi-cloud scenario, you use multiple public cloud providers. Maybe you use different features from different cloud providers. Or maybe you started your cloud journey with one provider and are in the process of migrating to a different provider. Regardless, in a multi-cloud environment you deal with two (or more) public cloud providers and manage resources and security in both environments.

**Azure Arc**
Azure Arc is a set of technologies that **_helps manage your cloud environment._** Azure Arc can help manage your cloud environment, whether it's a public cloud solely on Azure, a private cloud in your datacenter, a hybrid configuration, or even a multi-cloud environment running on multiple cloud providers at once.

Azure VMware Solution
What if you’re already established with VMware in a private cloud environment but want to migrate to a public or hybrid cloud? Azure VMware Solution lets you run your VMware workloads in Azure with seamless integration and scalability.

## Identify appropriate use cases for each cloud model

## Describe the consumption-based model

## Compare cloud pricing models

## Describe serverless