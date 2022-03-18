# Install blast backend online


* Run the install script

`# ./blast_backend_online_installer.sh`


* Config the UWSGI

`# cd /opt/blast.eu.com/backend`

`# vim main.ini`


* Config backend config file

`# cd /etc/blast.eu.com`

`# vim backend.yml`


* Create blast indices for elasticsearch

`# cd /opt/blast.eu.com/builder`

`# ./builder.sh`


* Enable backend service

`# systemctl enable backend.blast.eu.com.service`


* Start backend service

`# systemctl start backend.blast.eu.com.service`




# Install blast frontend online

* Run the install script

`./blast_frontend_online_installer.sh`

* Update frontend config **OPTIONAL**

`# cd /etc/blast.eu.com`

`# vim blast_frontend_active.conf`

* Config frontend loopback

`# cd /opt/blast.eu.com/frontend/static/js`

`# vim frontend.js`

* Enable frontend service

`# systemctl enable frontend.blast.eu.com.service`

* Start frontend service

`# systemctl start frontend.blast.eu.com.service`