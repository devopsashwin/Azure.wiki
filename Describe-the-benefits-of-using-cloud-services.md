# After completing this module, you’ll be able to:

source :
https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/2-high-availability-scalability-cloud

# Describe the benefits of high **availability **and **scalability **in the cloud.
# Describe the benefits of **reliability **and **predictability **in the cloud.
# Describe the benefits of **security **and **governance **in the cloud.
# Describe the benefits of **manageability **in the cloud.

# Describe the benefits of high **availability **and **scalability **in the cloud.
When building or deploying a cloud application, two of the biggest considerations are **uptime (or availability) **and the ability to** handle demand (or scale).**

When you’re architecting your solution, you’ll need to account for service availability guarantees. Azure is a highly available cloud environment with uptime guarantees depending on the service. These guarantees are part of the **service-level agreements (SLAs).**

Azure SLA's are calculated in % , availability (up time) 
Each Azure Services have their own SLA, there is a big difference between 99 % and 99.99 % uptime

video : https://www.microsoft.com/en-us/videoplayer/embed/RWEA4z?postJsllMsg=true


## High Availability : HA
ability of system to remain operational to users during planned or unplanned outages
**Planned outages **: Make changes to system ,security patches , DB maintenance , app to be updated , hardware replacement , migrating to new hosting provider
**Unplanned outage** : Hardware failure , network disruption, power outage , natural disasters , cyber attacks, software bugs, poor scaling /architecute design

### Methods to mitigate planned outage :
1. Gradual deployment strategy : 1-10-100 , testing and monitoring the deployment , Easy rollback plan ,small deployments ,Frequent deployments, automation .

### Methods to mitigate un-planned outage :
1. Every single core component has redundancy 
2. User Azure's built-in Feature for availability 
* availability sets
* availability zones
* cross-region load balancing /front door

3.constant health monitoring 
4.automation 
5.strong security practices
6.geographically distributed
7.Have a disaster recovery plan and test the disaster recovery plan
8. Load testing 
  
summary:
conscious efforts to avoid source of downtime 

## Scalability

Another major benefit of cloud computing is the scalability of cloud resources. Scalability refers to the ability to adjust resources to meet demand. If you suddenly experience peak traffic and your systems are overwhelmed, the ability to scale means you can add more resources to better handle the increased demand.

The other benefit of scalability is that you aren't overpaying for services. Because the cloud is a consumption-based model, you only pay for what you use. If demand drops off, you can reduce your resources and thereby reduce your costs.

Scaling generally comes in two varieties: vertical and horizontal. Vertical scaling is focused on increasing or decreasing the capabilities of resources. Horizontal scaling is adding or subtracting the number of resources.

Vertical scaling
With vertical scaling, if you were developing an app and you needed more processing power, you could vertically scale up to add more CPUs or RAM to the virtual machine. Conversely, if you realized you had over-specified the needs, you could vertically scale down by lowering the CPU or RAM specifications.

Horizontal scaling
With horizontal scaling, if you suddenly experienced a steep jump in demand, your deployed resources could be scaled out (either automatically or manually). For example, you could add additional virtual machines or containers, scaling out. In the same manner, if there was a significant drop in demand, deployed resources could be scaled in (either automatically or manually), scaling in.

-- Course --
ability of system to accommodate increasing or decreasing demand by **adding or removing resources **as needed 

Why ?
* Allows system to **adapt to changing usage patterns** and handle increased traffic without requiring changes to application code or system design 

Does traffic fluctuate ?
* some business have traffic that fluctuates  based on time of day or day of the year 
* E-commerce website have Black Friday
* school registration are busy in Sep
* tax systems are busy in April

Can you expand the capacity of a system very easily by adding more servers
## types of scaling 

### Vertical Scaling : 
**scaling up** or **scaling down **
* adding more resources to a single server
* increase amount of memory , the number of CPU;s
* There is an upper limit to this 
* azure - 96 vCPUs, 384 GB memory 
**Does not improve availability **

### Horizontal Scaling : 
**Scaling Out** or **Scaling In**
Adding more servers to a system
no limits to scaling 
Additional complexities for load balancing 
**can improve availability **

Impact on system cost:

adding more resources to a system adds to cost
reducing resources can reduce the cost
Having scalable systems allows for a system to be perfectly sized



### Elasticity : 
* ability of system to **quickly and easily scale up or dow**n the amount of resources that a system uses in response to changing demand 
* system is almost like rubber band 
* this involves **automation **
* often calling as autoscaling 
* system monitors some metric (such as CPU utilization to determine how busy a system is 
* adds resources when it exceeds a limit for being busy
* Remove resources when it falls below a limit for being not busy

More efficient and cost-effective use of resources
minimize computing waste resources paid for and not used
self-hosted systems ten to have a large percentage of over-provisioned resources for anticipated future growth 

Save Here and Spend There


High quality Services
Availability : 
Reliability
Predictability

how a cloud computing platform is able to provide high quality service 



# Describe the benefits of **reliability **and **predictability **in the cloud.

Reliability is the ability of a system to recover from failures and continue to function. It's also one of the pillars of the Microsoft Azure Well-Architected Framework.

The cloud, by virtue of its decentralized design, naturally supports a reliable and resilient infrastructure. With a decentralized design, the cloud enables you to have resources deployed in regions around the world. With this global scale, even if one region has a catastrophic event other regions are still up and running. You can design your applications to automatically take advantage of this increased reliability. In some cases, your cloud environment itself will automatically shift to a different region for you, with no action needed on your part.

-course-

ability of system to be accessible and useable by users when they need it --> availability 

Reliability:
Ability of system to perform its **intended function without interruption and with high degree of accuracy** 

A system can be highly available to users
in that it responds instantly to every request
however, the system itself might be high unreliable 
Ex: app that loses data when you upload a file

availability is the appearance to the end users
reliability  is the underlying truth 

Why ?
Cloud provider is doing everything to make the platform reliable 
transparency during service issues

how ?
Auto-scaling
Multi region deployments
Data backup and replication
health Probes and self-healing

### Predictability 
Predictability in the cloud lets you move forward with confidence. Predictability can be focused on **performance predictability or cost predictability**. Both performance and cost predictability are heavily influenced by the Microsoft Azure Well-Architected Framework. Deploy a solution that’s built around this framework and you have a solution whose cost and performance are predictable.

### Performance
Performance predictability focuses on predicting the resources needed to deliver a positive experience for your customers. Autoscaling, load balancing, and high availability are just some of the cloud concepts that support performance predictability. If you suddenly need more resources, autoscaling can deploy additional resources to meet the demand, and then scale back when the demand drops. Or if the traffic is heavily focused on one area, load balancing will help redirect some of the overload to less stressed areas.

### Cost
Cost predictability is focused on predicting or forecasting the cost of the cloud spend. With the cloud, you can track your resource use in real time, monitor resources to ensure that you’re using them in the most efficient way, and apply data analytics to find patterns and trends that help better plan resource deployments. By operating in the cloud and using cloud analytics and information, you can predict future costs and adjust your resources as needed. You can even use tools like the **Total Cost of Ownership (TCO) or Pricing Calculator** to get an estimate of potential cloud spend.

-course- 
Ability to forecast and control the performance behavior of a system 
ability to predict future costs

why ?
Predictability gives you the confidence that system will continue to perform at the expected level in the future
you wont get a crazy bill unexpectedly 

how?
auto-scaling
Load balancing
Different instances types, sizes, pricing tiers
Cost management tools 
API for budgeting
Pricing Calculators


# Describe the benefits of **security **and **governance **in the cloud.

Whether you’re deploying infrastructure as a service or software as a service, cloud features support governance and compliance. Things like set templates help ensure that all your deployed resources meet corporate standards and government regulatory requirements. Plus, you can update all your deployed resources to new standards as standards change. Cloud-based auditing helps flag any resource that’s out of compliance with your corporate standards and provides mitigation strategies. Depending on your operating model, software patches and updates may also automatically be applied, which helps with both governance and security.

On the security side, you can find a cloud solution that matches your security needs. If you want maximum control of security, infrastructure as a service provides you with physical resources but lets you manage the operating systems and installed software, including patches and maintenance. If you want patches and maintenance taken care of automatically, platform as a service or software as a service deployments may be the best cloud strategies for you.

And because the cloud is intended as an over-the-internet delivery of IT resources, cloud providers are typically well suited to handle things like distributed denial of service (DDoS) attacks, making your network more robust and secure.

By establishing a good governance footprint early, you can keep your cloud footprint updated, secure, and well managed.

-course-
Security:
Cloud providers are massive targets for hackers and they rightly spend money and effort on platform security
Cloud providers have security audits and compliance certifications 
Provide customers the tools they need to enable and monitor security with their own applications/ data.

why?
security is fundamental challenge in IT
you wanto have confidence that your cloud provider cannot be easily hacked

how ?
Industry standards compliance certificates
MSRC - Microsoft Security response Center 
always on DDoS , deny flood of request coming 
Azure Policies and BluePrint
RBAC --> role based access control
Azure active directory 
Always up-to-date platform services
Update management
Encryption by default
Azure Firewall  

--governance--
how your organization choose to do business
process of defining, implementing and monitoring a framework of policies that guides an organizations could operation's 

why?
Policies are followed in cloud
basic auditing and reporting as well as enforcements 
compliant with industry standards such as GDPR, HIPPA or PCC

How ?
Azure Policy & BluePrint
Management Groups
Custom Roles
Soft Delete (protecting accidental deletes )
Guides and best practices such as Could Adoption Framework


# Describe the benefits of **manageability **in the cloud.

A major benefit of cloud computing is the manageability options. There are two types of manageability for cloud computing that you’ll learn about in this series, and both are excellent benefits.

### Management of the cloud
Management of the cloud speaks to managing your cloud resources. In the cloud, you can:

Automatically scale resource deployment based on need.
Deploy resources based on a preconfigured template, removing the need for manual configuration.
Monitor the health of resources and automatically replace failing resources.
Receive automatic alerts based on configured metrics, so you’re aware of performance in real time.

### Management in the cloud
Management in the cloud speaks to how you’re able to manage your cloud environment and resources. You can manage these:

Through a web portal.
Using a command line interface.
Using APIs.
Using PowerShell.

-Course-
Manageability 

Management of the cloud : advantage of cloud services
Templates
automation
Scaling
Monitoring and alerts
Self-healing 

Management in the cloud:
Web Portal
Command line interfaces and scripts
REST API's
PowerShell 

Why?

How easy is it to work with your application in cloud impacts cost, performance, security and other priorities 

How ?
Azure Portal
CLI
PowerShell
cloud shell
rest API
programmatic methods

consolidated monitoring and alerting system 
ability to user ARM templates , Bicep, terraform etc
autoscaling of most types of compute resource's 