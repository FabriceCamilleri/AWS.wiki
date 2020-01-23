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

### Python virtual environments
- With pew: 
  - `pip3 install pew`
  - `pew new fabenv` to create an environment
  - `pew rm myenv` to remove an environment
  - `pew ls`to list existing environments
  - `pew workon fabenv`
  - `exit` to leave the virtual environment

- Using pip to list, save and install an environment packages
  - `pip3 freeze` to list all packages installed in an environment
  - `pip3 freeze > myenv.txt` to save the list in a txt file
  - `pip3 install -r myenv.txt` to install all the packages listed in a txt file

- With conda: 
  - `wget https://repo.anaconda.com/archive/Anaconda3-2019.03-Linux-x86_64.sh`
  - `sudo bash Anaconda3-2019.03-Linux-x86_64.sh`
  - `conda create -n myenv2.7 python=2.7` to create an environment using a specific python version
  - `conda activate myenv2.7` to activate a environment

- Pew is lighter than conda. Conda allows using a specific python version.

### Linking python virtual environments to Jupyter
This can be done using ipykernel.
- to install it: `pip3 install ipykernel`
- to configure it when being on a virtual environment: `python3 -m ipykernel install --user --name=NameThatWillAppearInJupyter`. 



Others:
to use ssh tunneling:
`use ssh tunneling!!!  ssh -i "C:\Users\ddalt\Desktop\DSTI\AWS\FabriceKP.pem" -L 8000:localhost:8888 ubuntu@ec2-34-229-63-109.compute-1.amazonaws.com`




