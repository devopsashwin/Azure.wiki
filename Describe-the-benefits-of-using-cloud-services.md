# After completing this module, you’ll be able to:

source :
https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/2-high-availability-scalability-cloud

# Describe the benefits of high **availability **and **scalability **in the cloud.
# Describe the benefits of **reliability **and **predictability **in the cloud.
# Describe the benefits of **security **and **governance **in the cloud.
# Describe the benefits of **manageability **in the cloud.

## High Availability : HA
ability of system to remain operational to users during planned or unplanned outages
**Planned outages **: Make changes to system ,security patches , DB maintenance , app to be updated , hardware replacement , migrating to new hosting provider
**Unplanned outage** : Hardware failure , network disruption, power outage , natural disasters , cyber attacks, software bugs, poor scaling /architecute design

### Methods to mitigate planned outage :
1. Gradual deployment strategy : 1-10-100 , testing and monitoring the deployment , Easy rollback plan ,small deployments ,Frequent deployments,automation 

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






