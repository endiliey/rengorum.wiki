Python 3.6
`sudo add-apt-repository ppa:deadsnakes/ppa`
`sudo apt-get update`
`sudo apt-get install python3.6`

PostgreSQL
`sudo apt-get -y install postgresql postgresql-contrib`

NGINX
`sudo apt-get -y install nginx`

Supervisor
`sudo apt-get -y install supervisor`
`sudo systemctl enable supervisor`
`sudo systemctl start supervisor`

Virtualenv
`wget https://bootstrap.pypa.io/get-pip.py`
`sudo python3.6 get-pip.py`
`sudo pip3.6 install virtualenv`