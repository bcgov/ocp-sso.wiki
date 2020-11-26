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


## Resource Baseline from K6 testing:
To capture the baseline of resource require, repeat K6 test suits with different level of user load and analyze the average test results and resource status. K6 test cases are designed to simulate common SSO usage; running tests with concurrent sessions represent the total traffic coming to an SSO instance. The tested SSO instance is deployed in sandbox environment with the same configuration as of production SSO and same production database size.

### Test config:
- each test suit will run for 5 mins (300 sec)
- iterate with 3 KC users
- run the same test config for at least 5 times to obtain an average
- starting from 40 VU per sec, and increase to 120

### Application config:
- 3 SSO app pods
- no autoscaler

### Results:
- All test cases passed with no error message or logs from SSO pods
- **Average request duration time: 250ms - 2s**
- Quickest request duration time: ~5ms with 40VU
- Slowest request duration time: ~ 17s with 120VU
  - starting at 80VU, the longest request duration would reach more than 10s, which is caused by BD connection slowness (primary pod approaching/over CPU limit)
- 60VU seemed to be a good baseline for testing on common SSO operational tasks

| Concurrent sessions | avg request duration time | max request duration time | avg SSO app pods CPU & Memory peak | avg DB primary pod CPU & Memory peak |
|--- |--- |--- |--- |--- |
| 40 | 243.85ms | 4.7s | 0.52 cores & 569 MiB | 0.2 cores & 689.3 MiB|
| 60 | 683.76ms | 6.5s | 0.47 cores & 600 MiB | 0.226 cores & 699 MiB|
| 80 | 1.31s | 14s | 0.53 cores & 613 MiB | 0.249 cores & 694 MiB |
| 120 | 2.3s | 17s | 0.6 cores & 630 MiB | 0.253 cores & 710 MiB |


## Service Expectations
Running K6 test suits (with baseline config) while executing specific operational task. The average test result would serve as an indicator of service expectation during those different operational tasks, such as service downtime or slowness duration. The following are the most common tasks identified and the corresponding service behaviour.

### Test and Application config:
- same as baseline config
- currently using 60VU

### DB Operational tasks
>Result collection is currently in progress

