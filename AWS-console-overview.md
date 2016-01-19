This document describes the setup of AWS console 

1)	We have a public and private VPC subnets that house our servers, we use 10.0.1.x subnet to keep our stage servers, this subnet is accessible via Bastion host or VPN , preferred method for accessing the servers is via VPN. 
2)	DB and middle tier servers should reside in private subnet and are not accessible from internet , web servers are accessible from the internet and reside in 10.0.3.x subnet and have an Elastic static ip address that does not change.
