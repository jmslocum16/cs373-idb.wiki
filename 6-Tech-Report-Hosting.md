## Hosting 

The current iteration of the site is running on a Rackspace VM, running the apache2 web server and using the mod_wsgi module. The mod_wsgi module provides apache2 with an interface for hosting any Python application that implements WSGI (Web Server Gateway Interface), which is what Flask is built on (as well as the Jinja2 template engine). Some other options that could have been used for this project include Django, CherryPy, Pyramid, or even implementing the WSGI directly and pointing Apache to it. Flask was a better choice than many other options because it is very well documented, there are many examples and tutorials to follow for just about anything desirable, and the template engine comes built in which simplifies setup and configuration issues.
 
Here is the apache2 configuration we set up: 
 
    <VirtualHost *:80>
                ServerName nbadb.ddns.net
                ServerAdmin admin@mywebsite.com
                WSGIScriptAlias / /home/project/cs373-idb/serve.wsgi
                <Directory /home/project/cs373-idb/>
                        Order allow,deny
                        Allow from all
                        Require all granted
                </Directory>
                Alias /static /home/project/cs373-idb/static_html
                <Directory /home/project/cs373-idb/static/>
                        Order allow,deny
                        Allow from all
                        Require all granted
                </Directory>
                ErrorLog ${APACHE_LOG_DIR}/error.log
                LogLevel warn
                CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>

The 'Require all granted' argument was added in after we experienced permission problems when trying to access the site. It turns out, in the newest version of apache2, the default argument is 'Require all denied', which denies all permission requests. This is done to prevent cases where a misconfigured site uses 'Allow from all', on the wrong directory, which would grant improper read access to files users are not supposed to see. 

Two fixes to this are to change the default value in apache2 configuration to 'Require all allow', or individually add 'Require all allow' to each directory entry in a site's configuration file. The latter is generally regarded as the safer option. 

The WSGIScriptAlias argument points to the WSGI script that gets run when apache2 gets a request for the site's root directory. The script does necessary initialization and then passes along our flask application's module to apache when is then run. 