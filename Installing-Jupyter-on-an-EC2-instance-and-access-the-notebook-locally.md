### Not finalised ## 

**Goal:**

- Install Jupyter notebook on an EC2 instance and access it from any computer. 
- Create python dev environment using conda and pew
- Link those environments to Jupyter

### Create EC2 instance with Ubuntu
Connect to the EC2 instance
send a file: example scp -i "ssh/FabriceKP.pem" "/mnt/c/Users/ddalt/Desktop/DSTI/AWS/script.py" ubuntu@ec2-34-229-63-109.compute-1.amazonaws.com:
or use winscp

### Configure the EC2 instance:
- get the last update for ubuntu `sudo apt-get update`
- check the version of python and pip: `python --version`   `pip --version`  `python3 --version`   `pip3 --version`
- install python3: `sudo apt install python3.7`
- install pip3: `sudo apt-get install python3-pip`
- install jupyter: `pip3 install jupyter`
- launch Jupyter in the background (not in the current session) and allow any IP address to connect to the notebook: `nohup sudo jupyter notebook --allow-root --ip 0.0.0.0 --port 8888&`

### Python envionments
- With pew: 
  - pip3 install pew
  - pew new fabenv
  - pew ls
  - pew workon fabenv
  - exit
- With conda: 
  - wget https://repo.anaconda.com/archive/Anaconda3-2019.03-Linux-x86_64.sh
  - sudo bash Anaconda3-2019.03-Linux-x86_64.sh




Others:
to use ssh tunneling:
`use ssh tunneling!!!  ssh -i "C:\Users\ddalt\Desktop\DSTI\AWS\FabriceKP.pem" -L 8000:localhost:8888 ubuntu@ec2-34-229-63-109.compute-1.amazonaws.com`




