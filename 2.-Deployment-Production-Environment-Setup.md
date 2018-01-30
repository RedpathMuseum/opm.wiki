# Installing packages with YUM
1. Run the following commands:

**sudo yum install epel-release**

**sudo yum install nginx**

**sudo yum install python34**

**sudo yum install uwsgi**

**sudo yum install uwsgi-plugin-python3**

**sudo  yum install python-pip python-devel gcc mysql-devel python34-devel.x86_64 netstat**

**sudo yum install docker**

* Note that you could install all packages with one command, but I seperated it in multiple commands to see more clearly the different packages.
Also note that we are installing NGINX, UWSGI and its Python 3 plugin, Docker, Python 3.4 and a bunch of related packages.

2. Install more packages with YUM
Run the following commands

**sudo yum install python34-setuptools**

**sudo yum easy_install-3.4 pip**
*Note that we are installing PIP

3. Install VirtualEnv with PIP
**pip3 install virtualenv**

4. Create new Virtual Environment with VENV
* Go to /var/www/my_venvs
* Inside my_venvs folder run:
**sudo virtualenv new_venv_name**

5. Activating start the new venv
source /var/www/my_venvs/new_venv_name/bin/activate

6. Install python dependencies in new venv:
* Go to the requirements.txt file and run this comman run:

**pip install -r requirements.txt**

