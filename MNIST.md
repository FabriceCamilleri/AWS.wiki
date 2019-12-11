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
- launch jupyter 
- create new conda environment `conda create -n nameofyourenv python=3.6`
- `conda install nb_conda`
- install git: sudo apt-get install git    git clone https://github.com/leodsti/AWS_Tutorials.git
