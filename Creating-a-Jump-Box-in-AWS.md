![JumpBox](https://user-images.githubusercontent.com/58220818/72978603-0e930300-3dd7-11ea-9a73-c337112b1aee.png)


In AWS
* Create one VPC with one IGW
* Create 2 subnets
   * one public subnet, with a route table forwarding all non local address to the IGW
   * one private subnet, with a route table forwarding all non local address to the NAT. This will be done after the NAT is created in the following steps

* create one EC2 instance in the public subnet containing a NAT image with a security group allowing all ICMP connections
* create one EC2 instance  in the public subnet with a security group allowing all ICMP connections
* create one EC2 instance in the private subnet with a security group allowing all ICMP and SSH connection
* assign one public IP address to the Jump Box
* assign one public IP address to the NAT
* disable source/destination checking on the NAT server.
* Connect to the Jumb Box
* From the Jump box, connect to the FI (we may need to upload the key.pem via FTP, hence installing a FTP server on the Jump Box)
* From the FI do the PING



