## Goal:
- train on a machine with Jupyter
- deploy on a Back End
- Acces to Front End

## Training machine
- EC2 with Ubuntu
- get the last updates
- Install Anaconda: 
`wget https://repo.anaconda.com/archive/Anaconda3-2019.03-Linux-x86_64.sh`
`sudo bash Anaconda3-2019.03-Linux-x86_64.sh`   `export PATH=~/anaconda3/bin:$PATH `
- launch jupyter `jupyter notebook --allow-root --ip 0.0.0.0 --port 8888`
- Go on Jupyter notebook via your local machine on a browser and activate the token
- On Jupyter webpage > New > Terminal
  - Create new conda environment `conda create -n nameofyourenv python=3.6`
  - `conda install nb_conda`
  - `conda init ` always restart the shell after this
  - activate the new environment `conda activate nameofyourenv `
  - `conda install ipykernel`
  - `ipython kernel install --user --name=nameyouwanttodisplay`
  - conda install keras
  - conda install opencv
- Get notebook from Leo's GitHub
  - install git: `sudo apt-get install git`    
  - clone: `git clone https://github.com/leodsti/AWS_Tutorials.git`


## Front End machine
- Ubuntu EC2 instance with security group allowing SSH, HTTP and HTTPS
- Install Apache: sudo apt install apache2
- Get notbook from Leo
  - install git: `sudo apt-get install git`    
  - clone: `git clone https://github.com/leodsti/AWS_Tutorials.git`
- Copy index.html and static folder from Leo to Apache `sudo cp ~/AWS_Tutorials/MNIST/index.html /var/www/html/index.html`
- (or move using mv command)
- Index page available in the browser just typing the IP address of the machine
- Update index.html with the IP@ of the Back End (once it is set up)

## Back End machine
- Ubuntu EC2 machine, with security group allowing SSH and TCP 5000 port
- Install the last updates, pip3
- Install keras: pip3 install keras
- Install tensorflow: pip3 install --upgrade tensorflow
- Install pip3 install -U flask-cors
- Uninstall scipy: pip3 uninstall scipy
- Install scipy 1.0.0: pip3 install scipy==1.0.0
- + a lot of other install to come back to the version as in requirements.txt here: https://github.com/leodsti/AWS_Tutorials/blob/master/MNIST/requirements.txt
- Run the python code python3 keras_flask.py


![image](https://user-images.githubusercontent.com/58220818/70660742-2d906800-1c63-11ea-804b-93dcbbc239f8.png)