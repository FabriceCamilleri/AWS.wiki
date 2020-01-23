Goal: accessing a MYQSL DB on AWS RDS from an AWS EC2 instance using python.

Steps:

## 1/ create a VPC a 2 subnets**
- create a new VPC or use an existing one with both the DNS resolution and DNS hostnames enabled
- create one public subnet 
- create another subnet (private or public) on a different AZ as the previous one (requested to create the RDS instance)

## 2/ create a MYSQL DB on AWS RDS**
- Create a MYSQL instance using the VPC previously created or set up
- giving a name, user, pwd 
- No Publicly accessible
- With a new security group

## 3/ create a Role in IAM**
- AWS service role for EC2 instance as trusted entity
- given as permission the policy AmazonRDSFullAccess 

## 4/ create an EC2 instance**
- in the VPC / public subnet created in step 1
- creating a new security group opening the SSH port
- assigning the role created in step 3
- with an public IP

## 5/ Setting up the security groups**
- security group of the RDS instance: TCP port 3306 (done per default)
- security group of the EC2 instance: SSH port 22

## 6/ On the EC2 instance**
- log in on the instance with SSH
- install the last update: sudo yum -y update
- install last python version sudo yum install python3
- install pip: sudo python get-pip.py
- install pymsql: sudo pip install pymsql
- launch python: python
- run the following code
`db = pymysql.connect("mydb.cjxuubokfqli.us-east-1.rds.amazonaws.com","admin","admin1234","thedatabase" )`
`cursorObject= db.cursor()`
`sqlQuery= "show tables"`
`cursorObject.execute(sqlQuery)`
`rows= cursorObject.fetchall()`
`print(rows)`

![image](https://user-images.githubusercontent.com/58220818/69988410-e529c980-1541-11ea-842a-6aa2a7984c74.png)