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


# Describe the benefits of **reliability **and **predictability **in the cloud.

Elasticity : 
* ability of system to **quickly and easily scale up or dow**n the amount of resources that a system uses in response to changing demand 
* system is almost like rubber band 
* this involves **automation **
* often calling as autoscaling 
* system monitors some metric (such as CPU utilization to determine how busy a system is 
* adds resources when it exceeds a limit for being busy
* Remove resources when it falls below a limit for being not busy

More efficient and cost-effective use of resources
minimize computing waste resources paid for and not used




