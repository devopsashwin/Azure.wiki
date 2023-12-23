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
When comparing IT infrastructure models, there are two types of expenses to consider. **Capital expenditure (CapEx) and operational expenditure (OpEx).**

CapEx is typically a **one-time, up-front expenditure to purchase or secure tangible resources**. A new building, repaving the parking lot, building a datacenter, or buying a company vehicle are examples of CapEx.

In contrast,** OpEx is spending money on services or products over time.** Renting a convention center, leasing a company vehicle, or signing up for cloud services are all examples of OpEx.

Cloud computing falls under** OpEx because cloud computing operates on a consumption-based model**. With cloud computing, you don’t pay for the physical infrastructure, the electricity, the security, or anything else associated with maintaining a datacenter. Instead, you pay for the IT resources you use. If you don’t use any IT resources this month, you don’t pay for any IT resources.

This consumption-based model has many benefits, including:

No upfront costs.
No need to purchase and manage costly infrastructure that users might not use to its fullest potential.
The ability to pay for more resources when they're needed.
The ability to stop paying for resources that are no longer needed.
With a traditional datacenter, you try to estimate the future resource needs. If you overestimate, you spend more on your datacenter than you need to and potentially waste money. If you underestimate, your datacenter will quickly reach capacity and your applications and services may suffer from decreased performance. Fixing an under-provisioned datacenter can take a long time. You may need to order, receive, and install more hardware. You'll also need to add power, cooling, and networking for the extra hardware.

In a cloud-based model, you don’t have to worry about getting the resource needs just right. If you find that you need more virtual machines, you add more. If the demand drops and you don’t need as many virtual machines, you remove machines as needed. Either way, you’re only paying for the virtual machines that you use, not the “extra capacity” that the cloud provider has on hand.

## Describe the consumption-based model


## Compare cloud pricing models

Cloud computing is the delivery of computing services over the internet by using a pay-as-you-go pricing model. You typically pay only for the cloud services you use, which helps you:

Plan and manage your operating costs.
Run your infrastructure more efficiently.
Scale as your business needs change.
To put it another way, cloud computing is a way to rent compute power and storage from someone else’s datacenter. You can treat cloud resources like you would resources in your own datacenter. However, unlike in your own datacenter, when you're done using cloud resources, you give them back. You’re billed only for what you use.

Instead of maintaining CPUs and storage in your datacenter, you rent them for the time that you need them. The cloud provider takes care of maintaining the underlying infrastructure for you. The cloud enables you to quickly solve your toughest business challenges and bring cutting-edge solutions to your users.

Factors affecting VM pricing :
1. Geographical Location
2. Instance Size
3. Bandwidth
4. Reservation/Savings Plan
5. Operating system SKU/License 
6. number of operations per seconds
7. Optical dedicated gateway 

55+ free services that can be used in Azure
* **Pay for time** --> Some services charge by time used  (virtual machine )
* **Pay for GB** --> usually pay for any data storage, fairly cheap --> .02 per month, also pay for network traffic to/from other region or to internet , incoming data is free 
* **Pay for Operations** --> charge per operations , read , write , list , delet , pay per message , pay per query to a database , usually very cheap per operations 

Pricing Calculator 

cloud pricing is complicated. 
https://azure.microsoft.com/en-us/pricing/calculator/
doc :
https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/pricing-calculator?wt.mc_id=searchAPI_azureportal_inproduct_rmskilling&sessionId=c0554ddea5994193a4ea35d1baffba74#access-the-azure-pricing-calculator

Summary:

https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/8-summary

## Describe serverless