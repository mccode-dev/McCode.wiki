### INSTALL

Get system-wide dependencies:

    $ sudo apt-get install libopenmpi-dev python-pip
    $ sudo apt-get install libsasl2-dev python-dev libldap2-dev libssl-dev
    $ sudo apt-get install python-virtualenv

Set up the virtual environment "mcvenv" and pip dependencies into it:

    $ virtualenv mcvenv
    $ source mcvenv/bin/activate
    $ pip install django simplejson django_auth_ldap uwsgi python-ldap

Download and install mcsimulator:

    $ source mcvenv/bin/activate
    $ git clone https://github.com/McStasMcXtrace/McWeb
    $ cd McWeb
    $ python manage.py syncdb
    $ python manage.py generate_docs
    $ ./bin/update-simulations.sh
    $ python manage.py populate_db
    $ cd ..

Set user rights to www-data for everything:

    $ sudo chown -R www-data:www-data mcvenv
    $ sudo chmod -R g+w mcvenv
    $ sudo chown -R www-data:www-data McWeb
    $ sudo chmod -R g+w McWeb

### CONFIGURE

* In the files <code>McWeb/mcweb_uwsgi.ini</code> and <code>McWeb/nginx/mcweb_nginx.conf</code>, change everything before "McWeb" in the paths in the to correspond to your setup (NOTE: "home" does not have McWeb in its path, but must still be changed to match your system)
* Change the server_name in <code>McWeb/nginx/mcweb_nginx.conf</code> to a name that is hosted by your system (e.g. mcstas-01.risoe.dk).
* Create a symlink from <code>/etc/nginx/sites-enabled/</code> to the file <code>McWeb/nginx/mcweb_nginx.conf</code>.
* Copy the file <code>McWeb/scripts/uwsgi</code> to <code>/etc/init.d/</code> and change the VIRTUALENV and DIR variable values at the top of the file. 

### RUN

Use the following to get mcsimulator online:

    $ sudo /etc/init.d/uwsgi start/stop/status

    $ sudo service nginx start/stop/status

NOTE: You must stop and start the webserver for changes to static content to take effect (and thus, after installing mcsimulator). You must also stop apache2, if it is running on your system (sudo service apache2 stop). Finally, please note that the entire path of folders containing the web app, all the way to "/", must have rx rights on them for www-data.