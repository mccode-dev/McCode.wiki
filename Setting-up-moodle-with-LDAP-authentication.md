Install dependencies for moodle:

    $ apt-get install php5-gd php5-xmlrpc php5-intl

Create a folder for moodledata - that needs to reside outside the webserver root, e.g. in /srv/moodledata. Should be owned by www-data:www-data

First, download the latest moodle from moodle.org, e.g.

    $ wget https://download.moodle.org/download.php/direct/stable29/moodle-2.9.3.tgz

Enable moodle in nginx using e.g.

<pre>
	location /moodle {
	        alias /srv/mcweb/moodle;
	}
</pre>

Point your browser to e.g. mcstas-01.risoe.dk/moodle to perform the installation. Perform suggested adjustments to e.g. Opcache