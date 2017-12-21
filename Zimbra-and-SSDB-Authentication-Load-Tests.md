# Single VM SSDB Test
## Environment
* All nodes are VMWare Virtual Machines with 2197.455 MHz virtual CPUs on 10Gb network.
* All users are in the same domain
* Mailboxes are split evenly between two mailbox nodes (mailbox1 and mailbox2)
* SSDB version 1.9.5 was used for testing

| Host  | OS       | Zimbra Version | Services  | vCPU Cores | Memory | Storage |
|-------|----------|----------------|-----------|------------|--------|---------|
| SSDB  |CentOS 6.9|             |ssdb 1.9.5    |1           | 2Gb    | 100GB    |
| LDAP1 |CentOS 6.9|8.8.6_GA_1905|stats, ldap|4           | 8Gb    | 100GB    |
| LDAP2 |CentOS 6.9|8.8.6_GA_1905|stats, ldap|8           | 16Gb   | 100GB    |
| MTA   |CentOS 6.9|8.8.6_GA_1905|amavis, AS/AV, opendkim, logger, memcached, mta, convertd, dnscache, stats, proxy, snmp, spell|8           | 16Gb   | 100GB    |
| mailbox1 |CentOS 6.9| 8.8.6_GA_1905|mailboxd, stats|16|32Gb|500GB|
| mailbox2 |CentOS 6.9| 8.8.6_GA_1905|mailboxd, stats|16|32Gb|500GB|

## Test scenario
JMeter is used to load Zimbra Web Client login page, submit login and password to the login form, extract authentication tokens and submit a subsequent GetAccountInfoRequest to SOAP API using the extracted authentication tokens. 
The test takes 15-30 minutes to run.
* Every login generates a new CSRF token.
* Every login generates a new AuthToken.
* CSRF and AuthTokens are stored as expiring KV pairs and SSDB deletes them when they expire.
* Each AuthToken is about 38 Bytes.
* Each CSRFToken is about 214 Bytes.

## Test results
### Single user, 1,000 authentications
Running the test scenario with a single user account 1,000 times results in **746 requests per minute**. Each request has an average **3ms turn-around** time.
### 10 users, 1,000 authentications each
Running the test scenario with 10 user accounts in parallel, where each account authenticates 1,000 times results in **7,034 requests per minute**. Each request has an average **3ms turn-around** time.
### 100 users, 1,000 authentications each
Running the test scenario with 100 user accounts in parallel, where each account authenticates 1,000 times results in **2,8753 requests per minute**. Each request has an average **5ms turn-around** time.
### 1,000 users, 1,000 authentications each
Running the test scenario with 1,000 user accounts in parallel, where each account authenticates 1,000 times results in multiple request failures. However, it is likely that the bottleneck is not SSDB, but Zimbra SOAP API.
### LDAP Freelist
LDAP Freelist status does not change during the tests described above. The following table summarizes freelist status of LDAP database before and after the tests

| Metric | Before | After |
|--------|--------|-------|
|Tree depth|1|1|
|Branch pages|0|0|
|Leaf pages|1|1|
|Overflow pages|0|0|
|Entries|5|5|
|Free pages|37|37|



