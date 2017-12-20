# Authentication Load Test w/o SSDB
In this test set up all authentication tokens and all CSR tokens are stored in Zimbra LDAP.

## Environment
* All nodes are VMWare Virtual Machines with 2197.455 MHz virtual CPUs on 10Gb network.
* All users are in the same domain
* Mailboxes are split evenly between two mailbox nodes (mailbox1 and mailbox2)

| Host  | OS       | Zimbra Version | Services  | vCPU Cores | Memory | Storage |
|-------|----------|----------------|-----------|------------|--------|---------|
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
* CSRF and AuthTokens are stored as multi-valued attributes.
* Whenever an AuthToken expires, it is removed from LDAP by updating the value of zimbraAuthToken attribute.
* Each AuthToken is about 38 Bytes.
* Each CSRFToken is about 214 Bytes.

## Concerns related to current LDAP-based implementation.
* CSRF and AuthTokens are removed by mailboxd when they expire but the entire value is updated (big writes to LDAP).
* Every time a new CSRF or AuthToken is generated the entire value is updated (big writes to LDAP).
* A account with about ~30,000 CSRF and AuthToken values has a entry larger than 9M.
* At every login the entire LDAP entry is transferred from LDAP to the mailboxd.
* Users get over 100,000 authtokens [104858](https://bugzilla.zimbra.com/show_bug.cgi?id=104858).
* LDAP replica servers fall out of sync with masters [104922](https://bugzilla.zimbra.com/show_bug.cgi?id=104922).
* Backups may fail [104947](https://bugzilla.zimbra.com/show_bug.cgi?id=104947).

The sustainability of the LDAP ephemeral data is very questionable in its current form. The big writes have to get redesigned to not happen for this to be sustainable.

## Test results
### Single user 10,000 authentications
Running the test scenario with a single user account 10,000 times. Performance of login requests degrades as more values are stored in LDAP. At the beginning of the test average request turn-around time is 3.8ms. By the end of the test, the turn-around time degrades to **59.8ms**. Throughput starts at **2,884 requests per second** and goes down to **787 requests per second**.

### LDAP Freelist
LDAP is increasing LMDB free table usage as token count increases. The following table summarizes freelist status of LDAP database before and after the tests

| Metric | Before | After |
|--------|--------|-------|
|Tree depth|1|1|
|Branch pages|0|0|
|Leaf pages|1|1|
|Overflow pages|0|**10**|
|Entries|9|5|
|Free pages|241|**4457**|

### 10 users 10,000 authentications each
Running the test scenario with 10 user accounts 10,000 times. Performance of login requests degrades as more values are stored in LDAP. At the beginning of the test average request turn-around time is 13.13ms. By the end of the test, the turn-around time degrades to **75.56ms**. Throughput starts at **13,776 requests per second** and goes down to **4,065 requests per second**.

### LDAP Freelist
LDAP is increasing LMDB free table usage as token count increases. The following table summarizes freelist status of LDAP database before and after the tests. Note, that even after expired tokens are deleted from LDAP, number free pages does not go down.

| Metric | Before | After |
|--------|--------|-------|
|Tree depth|1|1|
|Branch pages|0|0|
|Leaf pages|1|1|
|Overflow pages|10|**45**|
|Entries|5|20|
|Free pages|4457|**19560**|


