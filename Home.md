Welcome to the JUMPING-JIVE-Geodetic-Observatory-Wettzell wiki!

Here instruction about installation 

[Docker Running Seamlessly in Windows Subsystem Linux](https://youtu.be/wi-MGFhrad0)

[Setting Up Docker for Windows and WSL to Work Flawlessly
](https://nickjanetakis.com/blog/setting-up-docker-for-windows-and-wsl-to-work-flawlessly)


[Setting up and running Zabbix along with Nginx and PostgreSQL using Docker-compose](https://medium.com/@erbalvindersingh/setting-up-and-running-zabbix-along-with-nginx-and-postgresql-using-docker-compose-2b1f011b0ba6)



[Docker Beginner Tutorial 1](https://www.youtube.com/watch?v=wi-MGFhrad0&list=PLhW3qG5bs-L99pQsZ74f-LC-tOEsBp2rK)

# Github links:

https://github.com/monitoringartist/grafana-xxl

http://yallalabs.com/linux/how-to-integrate-grafana-with-zabbix-3-4/

https://computingforgeeks.com/how-to-install-grafana-6-on-ubuntu-18-04/

https://computingforgeeks.com/install-zabbix-server-ubuntu-18-04/

https://grafana.com/plugins/grafana-worldmap-panel/installation

https://www.youtube.com/watch?v=HtqN9KPWJ1Y

# Install Grafana 6 on Ubuntu / Debian

### Step 1: Update system

Ensure your Ubuntu / Debian system is up to date.

<pre class="wp-block-preformatted">sudo apt-get update  
sudo apt-get upgrade  
sudo reboot</pre>

### Step 2: Add Grafana 6 APT repository

Add Grafana gpg key which allows you to install signed packages.

    curl https://packages.grafana.com/gpg.key | sudo apt-key add -

Then install Grafana APT repository:

    sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"

Once the repository is added, proceed to update your Apt repositories and install Grafana

    sudo apt-get update
    sudo apt-get -y install grafana

Start grafana service.

<pre class="wp-block-preformatted">sudo systemctl start grafana-server  
sudo systemctl enable grafana-server</pre>

The `grafana-service` should now be running.

<pre class="wp-block-preformatted">$ **systemctl status grafana-server**  
 grafana-server.service - Grafana instance  
 Loaded: loaded (/usr/lib/systemd/system/grafana-server.service; disabled; vendor preset: enabled)  
 Active: active (**running**) since Thu 2019-04-18 10:49:09 PDT; 1min 38s ago  
  Docs: http://docs.grafana.org  
 Main PID: 4064 (grafana-server)  
 Tasks: 10 (limit: 1110)  
 CGroup: /system.slice/grafana-server.service  
        `-4064 /usr/sbin/grafana-server --config=/etc/grafana/grafana.ini --pidfile=/var/run/grafana/grafana-server.pid --packaging=deb cfg:defa   
 Apr 18 10:49:15 ubuntu-01 grafana-server[4064]: t=2019-04-18T10:49:15-0700 lvl=info msg="Initializing RemoteCache" logger=server  
 Apr 18 10:49:15 ubuntu-01 grafana-server[4064]: t=2019-04-18T10:49:15-0700 lvl=info msg="Initializing ServerLockService" logger=server  
 Apr 18 10:49:15 ubuntu-01 grafana-server[4064]: t=2019-04-18T10:49:15-0700 lvl=info msg="Initializing TracingService" logger=server  
 Apr 18 10:49:15 ubuntu-01 grafana-server[4064]: t=2019-04-18T10:49:15-0700 lvl=info msg="Initializing UsageStatsService" logger=server  
 Apr 18 10:49:15 ubuntu-01 grafana-server[4064]: t=2019-04-18T10:49:15-0700 lvl=info msg="Initializing UserAuthTokenService" logger=server  
 Apr 18 10:49:15 ubuntu-01 grafana-server[4064]: t=2019-04-18T10:49:15-0700 lvl=info msg="Initializing CleanUpService" logger=server  
 Apr 18 10:49:15 ubuntu-01 grafana-server[4064]: t=2019-04-18T10:49:15-0700 lvl=info msg="Initializing NotificationService" logger=server  
 Apr 18 10:49:15 ubuntu-01 grafana-server[4064]: t=2019-04-18T10:49:15-0700 lvl=info msg="Initializing ProvisioningService" logger=server  
 Apr 18 10:49:15 ubuntu-01 grafana-server[4064]: t=2019-04-18T10:49:15-0700 lvl=info msg="Initializing Stream Manager"  
 Apr 18 10:49:15 ubuntu-01 grafana-server[4064]: t=2019-04-18T10:49:15-0700 lvl=info msg="HTTP Server Listen" logger=http.server address=0.0.0.0:300</pre>

Ensure the service is set to run on boot.

<pre class="wp-block-preformatted">sudo systemctl enable grafana-server</pre>

### Step 3: Access Grafana 6 UI

Once the service has been started, you can access its web dashboard by visiting the server IP on port 3000.

If you have an active firewall, mostly ufw, allow port 3000 on the firewall.

<pre class="wp-block-preformatted">sudo ufw allow proto tcp from any to any port 3000</pre>

Now open your browser and enter server IP address and port 3000.

<figure class="wp-block-image">![](https://computingforgeeks.com/wp-content/uploads/2019/01/install-grafana-6-ubuntu-18-01-1024x541.png)

<noscript>![](https://computingforgeeks.com/wp-content/uploads/2019/01/install-grafana-6-ubuntu-18-01-1024x541.png)</noscript>

</figure>

Default logins are:

Username: **admin**  
Password: **admin**