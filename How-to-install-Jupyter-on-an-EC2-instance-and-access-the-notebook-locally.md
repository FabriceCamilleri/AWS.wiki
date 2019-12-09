Not finalised 
Goal:
- Install Jupyter notebook on an EC2 instance and access it from any computer. 
- Create python dev environment using conda and 
- 

Create EC2 instance with Ubuntu
Configure the EC2 instance:
- get the last update for ubuntu `sudo apt-get update`

apt-get install python-pip python-dev

pip install jupyter


send a file: scp -i "ssh/FabriceKP.pem" "/mnt/c/Users/ddalt/Desktop/DSTI/AWS/script.py" ubuntu@ec2-34-229-63-109.compute-1.amazonaws.com:
use ssh tunneling!!!  ssh -i "C:\Users\ddalt\Desktop\DSTI\AWS\FabriceKP.pem" -L 8000:localhost:8888 ubuntu@ec2-34-229-63-109.compute-1.amazonaws.com

nohup sudo jupyter notebook --allow-root --ip 0.0.0.0 --port 8888$

pip3 install pew
