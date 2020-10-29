## The Operational Profiling of Redhat SSO

Redhat SSO has been operational for quite some time. An increase in the utilization of SSO services has demanded further scrutiny in the operation of the Redhat SSO Deployment. At preset there is no formal SLA that can be provided for SSO. This is because the Redhat SSO Deployment hasn't be profiled historically to understand how it behaves during operation and how many failures it goes through. Also if the app were to go through an upgrade during business hours, which is typically the case, there is no quantitate measurements that have been done to better describe the impact to the tenants of the Redhat SSO Service.

## Redhat SSO historical usage

[The Sysdig Redhat SSO Dashboard](https://app.sysdigcloud.com/#/dashboards/157949?last=3600&scope=kubernetes.namespace.name%20in%20%28%22devops-sso-prod%22%29) provides a snapshot view of the application profile overtime. 

### Normal Operation

The Sysdig CPU Average consumption of the SSO Service in Production demonstrates the normal operation of the service is between __8AM and 6PM +- 1 hour__. This also is demonstrable by taking a look at the network traffic for the SSO Front End pods.

### CPU Consumption for SSO Frontend

Over a two week period:

- Historical CPU Average Range: `0.06 - .29`
- Historical CPU Peak Range: `0.5 - 1.19`


### Memory Consumption for SSO Frontend

Over a two week period:

- Historical Memory Average: `3.37Gb`
- Historical Memory Peak: `3.58Gb` 


### CPU Consumption for SSO Patroni

Over a two week period:

- Historical CPU Average Range: `0.09 - .12`
- Historical CPU Peak Range: `0.28 - 0.66`

### Memory Consumption for SSO Patroni

Over a two week period:

- Historical Memory Average: `1.98Gb`
- Historical Memory Peak: `144Gb` 
> the memory has no limit and can increase to available memory on the app node. I do not think this number is statistically relevant. 

