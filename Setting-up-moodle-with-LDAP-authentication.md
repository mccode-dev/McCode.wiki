First, download the latest moodle from moodle.org, e.g.
    $ wget https://download.moodle.org/download.php/direct/stable29/moodle-2.9.3.tgz

Enable moodle in nginx using e.g.

<pre>
location /moodle {
        alias /srv/mcweb/moodle;
}
</pre>