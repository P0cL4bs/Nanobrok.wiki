# Installation

The python version for install nanobrok-server is high python>=3.7 (I recommand this version). If you just want to use the tool, you can install Nanobrok-server in a few different ways according to what you find easiest.

- [virtualenv](https://github.com/P0cL4bs/Nanobrok/wiki/Installation#virtualenv)
- docker
- [heroku](https://github.com/P0cL4bs/Nanobrok/wiki/Installation#heroku)
- [VPS](https://github.com/P0cL4bs/Nanobrok/wiki/Installation#install-on-vps)

## Python

The python version is python3.7 or high.

``` console
sudo apt-get install python3.7 python3.7-dev, git
```

## Virtualenv

The nanobrok-server can be to install easily using the virtualenv, you should be install the virtualenv your python version.

### Installing virtualenv

Installing a virtualenv is done using pip, Python's package manager. follow a google tutorial how to install pip your Operational system (OS).

``` console
$ pip3 install virtualenv
```

### Close the nanobrok-server

now, the first thing to do is clone the project from github repository.

``` console
git clone https://github.com/P0cL4bs/Nanobrok.git
```

Next step is create your local enverioment with command bellow:

``` console
$ virtualenv -p python3.7 venv
```

### Activating a virtualenv

After creating a virtualenv, we need to activate it so that we can install the necessary project packages. For this, we use the following command:

- source venv/bin/activate (Linux ou macOS)
- venv/Scripts/Activate (Windows)

### Installing packages

With virtualenv enabled, we can install the necessary packages using the PIP itself:

``` console
$ pip install -r requirements.txt
```

if you got this message error from psycopg2:

``` console
ERROR: Could not find a version that satisfies the requirement psycopg2>=2.8.5 (from versions: 2.0.10, 2.0.11, 2.0.12, 2.0.13, 2.0.14, 2.2.0, 2.2.1, 2.2.2, 2.3.0, 2.3.1, 2.3.2, 2.4, 2.4.1, 2.4.2, 2.4.3, 2.4.4, 2.4.5, 2.4.6, 2.5, 2.5.1, 2.5.2, 2.5.3, 2.5.4, 2.5.5, 2.6, 2.6.1, 2.6.2, 2.7, 2.7.1, 2.7.2, 2.7.3, 2.7.3.1, 2.7.3.2, 2.7.4, 2.7.5, 2.7.6, 2.7.6.1, 2.7.7, 2.8, 2.8.1, 2.8.2, 2.8.3, 2.8.4, 2.8.5, 2.8.6, 2.9, 2.9.1)
ERROR: No matching distribution found for psycopg2>=2.8.5
```

### Debian/Ubuntu

Install the libpg and python3.7 dev :

``` console 
sudo apt install libpq-dev python3.7-dev
``` 

You might need to install python3.8-dev or similar for e.g. Python 3.8.

Try this and repeat the command pip above again, try to solve the problem with psycopg2:

``` console
sudo apt-get install postgresql
pip install psycopg2-binary
```


## Settings Nanobrok-server

### Database settings

By default nanobrok use the dababase of postgresql to save all data, but you can set your database manager in settings.toml, checkout [how to config connection URI with flask](https://flask-sqlalchemy.palletsprojects.com/en/2.x/config/#connection-uri-format).

### Using sqlite

The sqlite is a great way to use for test nanabrok in your localhost, it more easy to setup:

1 - Open the settings.toml file and find the `SQLALCHEMY_DATABASE_URI` in section [localhost].
2 - Now, you should be configure or set your .db file like this `'sqlite:///development.db'` the value of `SQLALCHEMY_DATABASE_URI` is a string with path of file sqlite.

### Settings file .env

The evenrioment is a great way to settings your server with more secure, in this file you should be add somes information about your env, and somes flag of flask, you need to create this file on current root folder of the project. see the example:

``` console
FLASK_ENV=development
FLASK_DEBUG=1
FLASK_APP=nanobrok.app:create_app()
```
look, the  variable `FLASK_ENV` is a name your section in **settings.toml** if you want to run with localhost settings your should be change this option on file `.env`. after that you can run the command: `flask run` for mount your server or use the makefile `make start`.

### Initial commands about

After create your .env file, now you can to settings,build and populate your database. the nanabrok-server have somes command line, checkout:

``` console
# type flask in terminal to show this
  add-user          Adds a new user to the database
  create-db         Creates database
  db                Perform database migrations.
  drop-db           Cleans database
  populate-db       Populate db with sample data
  populate-db-dev   Populate db with sample data
  populate-db-prod  Populate db with data for production
  routes            Show the routes for the app.
  run               Run a development server.
  shell             Runs a shell in the app context.
```

Commands:
This command bellow is used for create the tables into database file or manager.

``` console
flask create-db
```

This command bellow is used for populate the default user admin, after run this command it recommanded change the default username and password in file `nanobrok/ext/commands.py`.

``` console
$ flask populate-db
```

This command bellow is used for delete all tables into database.

``` console
$ flask drop-db
```

This command bellow s used for start the webserver (nanobrok-server) with flask application.

``` console
$ flask run
```

### How to use flask commands

frist of all, the commands `populate-db` and `create-db` is made for run after on setup your remote server, follow the steps for create the all tables in database and create the frist username and password of nanobrok-server:

``` console
$ flask create-db
$ flask populate-db
```

after that, the only thing you should do is run the service of nanobrok applicaiton, look the param `--host` is used when your is running in localhost:

``` console
$ flask run --host 0.0.0.0 --port 5000
```

now, open the browser type `http://localhost:50000` if your running in localhost.

## Heroku

comming soon.

## Install on VPS 

if you have a VPS (virtual private server), it great! because you can to install nanobrok-server easily. le't go...

### Ubuntu 18.04 or higher 

The first steps is install somes dependency for build your nanobrok-server. 

``` console
sudo apt-get install python3.7 python3.7-dev
sudo apt install gunicorn3
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.7 2
sudo pip3 install psycopg2-binary
```

ok, the first command is for python3.7, after that we need to install gunicorn3 for build your server in background process and change the default python for python3.7.

now, we need to clone the nanobrok-server, and install the all depedency of project.

``` console
git clone https://github.com/P0cL4bs/Nanobrok-server
cd Nanobrok-server
python3.7 -m pip install -r requirements.txt
```

now, we need to create the database and initial settings. for make this, open the file **settings.tmol** go to section development and change this: 

1 - set the `SECRET_KEY` for random string, type this on terminal:

``` console 
tr -dc A-Za-z0-9 </dev/urandom | head -c 20 ; echo ''
```

2 - change the `SQLALCHEMY_DATABASE_URI` like this, we should be use the sqlite for build us database, but you can use the postgresql if your want.

``` console
SQLALCHEMY_DATABASE_URI = 'sqlite:///development.db'
```

3 - The evenrioment is a great way to settings your server with more secure, in this file you should be add somes information about your env, and somes flags of flask, you need to create this file on current root folder of the project. see the example:

``` console
FLASK_ENV=development
FLASK_DEBUG=1
FLASK_APP=nanobrok.app:create_app()
```

ok, everything is great with settings.

### How to use self-signed certificates (HTTPS)

This focuses on generating the certificates for improves security with your connection with your device. This settings is great if you not have a domain to create a certificate valid for your domain. let' go...

Install [OpenSSL for ubuntu](https://cloudwafer.com/blog/installing-openssl-on-ubuntu-16-04-18-04/) ( OpenSSL is a Library that’ll help us implement secure websites using SSL and TLS proticols ) and then check if OpenSSL is installed properly, by typing the command below.

``` console 
$ openssl version
```

The next step is build a Domain name certificate, create a new file for server configuration, `domains.ext`. Here we can give the available private IPs (both IPv4 and v6) for the server. `192.168.101.150` is your public IP address.

``` console
domains.ext <---This is file name, not part of the file
subjectAltName = @alt_names
extendedKeyUsage = serverAuth

[alt_names]
IP.1 = 192.168.101.150
IP.2 = 192.168.100.150
```

Type the commands below to generate both CA certificates+keys and Server certificates+keys. CA — will be used by the Client’s browser and Server — for server, obviously. In the folder project nanobrok-server have a script called `create-cert-nanobrok.sh`, the argument is domains.ext file that we created above.

``` console
./create-cert-nanobrok.sh domains.ext 
```

if it goes well, your will see this message:

```  
Info:  The self-signed certificates has been generated successfully.
```

### How to install a CA

Now, we have  a `NanobrokCA.crt` this file should be used for allow to access your remote server with your browser. At this point, the site would load with a warning about self-signed certificates. In order to get a green lock, your new local CA has to be added to the trusted Root Certificate Authorities.

#### Windows 10: Chrome, IE11 & Edge

Windows 10 recognizes `.crt` files, so you can right-click on `NanobrokCA.crt` > `Install` to open the import dialog.

Make sure to select "Trusted Root Certification Authorities" and confirm.

You should now get a green lock in Chrome, IE11 and Edge.


#### Windows 10: Firefox

There are two ways to get the CA trusted in Firefox.

The simplest is to make Firefox use the Windows trusted Root CAs by going to `about:config`,
and setting `security.enterprise_roots.enabled` to `true`.

The other way is to import the certificate by going
to `about:preferences#privacy` > `Certificats` > `Import` > `NanobrokCA.pem` > `Confirm for websites`.


#### Android

You need to install the `NanobrokCA.crt` into android device phone for everything work fine. follow the steps

Method 1

1- Open your phone's Settings app.

2- Tap Security Advanced. Encryption & credentials.

3- Under "Credential storage," tap Install a certificate. Wi-Fi certificate.

3- In the top left, tap Menu .

4- Under "Open from," tap where you saved the certificate `NanobrokCA.crt`.

5- Tap the file. ...

6- Enter a name for the certificate.

7 - Tap OK.

Method 2

Send the `NanobrokCA.crt` for your android device and click for install.

### Create nanobrok Service

the last step is create a service from systemctl for better control the server. use the command `nano` to create a file in system service.

``` console
nano /etc/systemd/system/nanobrok.service
```

Past the code bellow with your settings folder path in `/root/nanobrok-server` and change the `root` for your username:

``` console
[Unit]
Description=Gunicorn service
After=network.target

[Service]
User=root
Group=www-data
WorkingDirectory=/root/nanobrok-server
ExecStart=/usr/bin/gunicorn3 -b 0.0.0.0:443 --certfile /root/nanobrok-server/serverNB.crt --keyfile /root/nanobrok-server/serverNB.key --workers 3 -w 1 --threads 100 -m 007 "nanobrok.app:create_app()" --preload --env FLASK_ENV=development 
```

now,reload the systemctl service

``` console
systemctl daemon-reload
```

great, now we should be create the tables and create the default username and password for do login in nanobrok-server, find the file `nanobrok/ext/commands.py` and change the variable bellow.

``` python
    """Populate db with sample data"""
    user_data = {
        "username": "yourusername",
        "password": "yourpassword",
    }
``` 

now, after that, run the command for create the table and populate the default user in system.

``` console
$ flask create-db
$ flask populate-db
```

so, the finish is run the service in background, checkout !

``` console 
sudo systemctl start nanobrok.service
```

do not forget to open the port into VPS settings.
keep doing, hack the planet!


Fonts VPS:

- https://gist.github.com/cecilemuller/9492b848eb8fe46d462abeb26656c4f8

- https://medium.com/@antelle/how-to-generate-a-self-signed-ssl-certificate-for-an-ip-address-f0dd8dddf754

- https://medium.com/junior-dev/how-to-secure-a-private-ip-address-with-https-nginx-ubuntu-ef8374dbfa4e

- https://blog.miguelgrinberg.com/post/running-your-flask-application-over-https







