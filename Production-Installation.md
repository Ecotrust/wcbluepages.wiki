# Server
## System Requirements
Provision a server with at least:
* 2 CPU
* 1 GB Memory
* 50 GB Disk
* Ubuntu 22.04 LTS (x64)
## Network
You will need access on:
* Port 8000: Optional TEMPORARY port for testing your installation
* Port 80: for HTTP
* Port 443: for HTTPS
* Port ???: for SSH (choose your own adventure!)
## Initial Setup
1. SSH into your server
1. Bring it up-to-date with:
   ```
   sudo apt update
   supo apt upgrade -y
   sudo apt install git -y
   ```
1. Set up your installation directory [ Replace `{USERNAME}` with your sudo user's name]:
   ```
   sudo mkdir /usr/local/apps
   cd /usr/local/apps
   sudo chown {USERNAME} ./
   git clone https://github.com/Ecotrust/wcbluepages.git
   cd ./wcbluepages
   ```
1. Install depencencies* and set up your virtual python environment:
   ```
   cd /usr/local/apps/wcbluepages/deploy/
   sudo ./production_linux_deps.sh
   ./linux_pyenv.sh
   source /usr/local/apps/env/bin/activate
   ```
   *__Note__: If NOT using Ubuntu 22.04 Jammy LTS, you will need to install each of the dependencies in `deploy/production_linux_deps.sh` by hand (unless you are running 20.04 Focal LTS, in which case you can run `deploy/linux_deps.sh` which was intended for development installation which is currently bound to Focal).

## DJ Alias:

`sudo vim /etc/bash.bashrc`

Add the following lines to the bottom:
```
alias dj="/usr/local/apps/env/bin/python /usr/local/apps/wcbluepages/bluepages/manage.py"
alias djrun="dj runserver 0.0.0.0:8000"
```

To use your new alias either log out and back in again, or run:
```
source /etc/bash.bashrc
```
From now on, every time you connect to the server you will have access to these shortcuts

## Database:
1. __Create Your Database User__ : Replace `{USERNAME}` with an appropriate username for your database user below. You will be prompted to provide a new `{PASSWORD}` as well.
   ```
   sudo -u postgres createuser -s -P {USERNAME}
   sudo -u postgres createdb -O {USERNAME} bluepages
   ```
1. Override default settings with your database user config:
   ```
   cp /usr/local/apps/wcbluepages/bluepages/bluepages/local_settings.py.template /usr/local/apps/wcbluepages/bluepages/bluepages/local_settings.py
   vim /usr/local/apps/wcbluepages/bluepages/bluepages/local_settings.py
   ```
   Replace the content in curly braces below with your `{USERNAME}` and `{PASSWORD}` values you created earlier in this step:
   ```
   DATABASES = {
       'default': {
           'ENGINE': 'django.contrib.gis.db.backends.postgis',
           'NAME': 'bluepages',
           'USER': '{USERNAME}',
           'PASSWORD': '{PASSWORD}',
           'HOST': 'localhost',
           'PORT': 5432,
       }
   }
   ```
1. Restart Postgres, then apply the database migrations
   ```
   sudo service postgresql restart
   dj migrate
   dj createsuperuser
   dj loaddata /usr/local/apps/wcbluepages/bluepages/address/fixtures/initial.json
   dj loaddata /usr/local/apps/wcbluepages/bluepages/app/fixtures/initial.json
   ```
