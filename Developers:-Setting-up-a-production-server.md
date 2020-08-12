This page provides a rough outline of how to set up a production instance of Spool. There are many ways to do this, and different users might have different needs that OPEnS lab (more security, less security, heavier traffic capabilities, etc.) that suggest different configurations. If your needs are different from the OPEnS lab, this guide may not be very useful to you.

## Required Resources 

To set up a production instance of Spool you need:
- Two servers with unique public IP addresses
- Cloudflare or another web application firewall
- An Auth0 setup for Spool
- A MongoDB cluster
- Two domain/subdomains with Cloudflare DNS pointed at the servers public-facing IP Address

This page assumes that you are running Ubuntu 18.04 LTS on the server. Unless otherwise stated, all commands are meant to be run on the servers.

## Unix Users
You want a spool user (Unix user) and user group. 
- Create the user with sudo permissions: `sudo adduser spool && sudo adduser spool sudo`
- Switch to the user: `su - spool`
- Add the SSH keys from the root user to the new user: `mkdir ~/.ssh && sudo cp /home/ubuntu/.ssh/authorized_keys ~/.ssh/authorized_keys`
- Ensure that password authentication for the SSH daemon is disabled: Edit /etc/ssh/sshd_config and add/find the lines (they are probably already in the file):
```
PermitRootLogin no
PasswordAuthentication no
```
Install Fail2Ban and enable it: `sudo apt-get install fail2ban && sudo systemctl enable fail2ban`

## IP tables and Cloudflare
If you are using Cloudflare as a WAF you'll need to configure the servers IP tables to accept the Cloudflare IPs but no others.

Install iptables-persist: `sudo apt-get install iptables-persistent`. Answer yes for both copies.

Setup the iptables firewall: Edit `/etc/iptables/rules.v4` include the following contents:
```
*filter
:INPUT ACCEPT [0:0]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]

# Allow localhost
-A INPUT -i lo -j ACCEPT
-A OUTPUT -o lo -j ACCEPT

# ICMP
-A INPUT -p icmp -j ACCEPT

# Incoming
-A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
# SSH
-A INPUT -p tcp -m tcp --dport 22 -j ACCEPT
# DROP EVERYTHING ELSE
-A INPUT -j DROP

# Outgoing
-A OUTPUT -j ACCEPT

# Routing
-A FORWARD -j DROP

COMMIT

*nat
:PREROUTING ACCEPT [0:0]
:INPUT ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
:POSTROUTING ACCEPT [0:0]

-A POSTROUTING -o eth0 -j MASQUERADE

COMMIT
```

Edit `/etc/iptables/rules.v6` include the following contents:

```
*nat
:PREROUTING ACCEPT [0:0]
:INPUT ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
:POSTROUTING ACCEPT [0:0]

-A POSTROUTING -o eth0  -j MASQUERADE

COMMIT

*filter
:INPUT ACCEPT [0:0]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]

# Allow localhost
-A INPUT -i lo -j ACCEPT
-A OUTPUT -o lo -j ACCEPT

# Incoming
-A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A INPUT -j DROP

# Outgoing
-A OUTPUT -j ACCEPT

# Routing
-A FORWARD -j DROP

COMMIT
```

Start the iptables rules: `sudo netfilter-persistent reload`.

### User-facing server

If this is the user-facing server, set up to accept traffic from the cloudflare proxy.

Add Cloudflare to the iptables:
``` bash
sudo iptables -F DOCKER-USER 
sudo iptables -I DOCKER-USER -j RETURN 
sudo iptables -I DOCKER-USER -p tcp -m multiport --dports http,https -j DROP
for ip in `curl -s https://www.cloudflare.com/ips-v4`;\ do sudo iptables -I INPUT -p tcp -m multiport --dports https -s $ip -j ACCEPT; sudo iptables -I DOCKER-USER -p tcp -i eth0 -m multiport --dports https -s $ip -j RETURN;\ done
sudo iptables -I DOCKER-USER -o eth0 -d 0.0.0.0/0 -j ACCEPT
Save the iptables: `sudo netfilter-persistent save`
```

Once this is set up, check that the server isn't available from its public-facing IP address but is available through the Cloudflare proxy.
An easy way to do this is to run `sudo python -m SimpleHTTPServer 443` and attempt to reach the server through the IP and through the proxy. The server should print an error message only with the proxy.

#### Troubleshooting Cloudflare iptables
To ensure it isn’t just a problem with the server/docker, run a python web server on 443 with
``` bash
sudo python -m SimpleHTTPServer 443
```
 Note: This is **NOT** secure/good practice so don’t leave it running when you stop troubleshooting.

Now try to access the server in the browser.
If there is no response and no connection message in the terminal the connecting is probably getting dropped by your iptables.

To confirm this, you can list the iptables and how many times each rule has been hit with 
``` bash
iptables -L -v -n --line-numbers
```
Copy the output of this command and save it somewhere. Now try to connect to the page again. Run
``` bash
iptables -L -v -n –line-numbers
```

again and use a [diff checker](https://www.diffchecker.com/diff) to see what iptable rules were hit when you requested the page. If you are hitting a rule that says drop then your connection is getting dropped and either your iptables or your proxy is setup incorrectly.

### Device Facing Server

If this is the device facing server, just add rules to accept TLS traffic.

``` bash
sudo iptables -I INPUT -p tcp --dport 443 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
sudo iptables -I OUTPUT -p tcp --sport 443 -m conntrack --ctstate ESTABLISHED -j ACCEPT
```

Save the configuration `sudo netfilter-persistent save`.

## Docker

[Install docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
Configure docker to start on boot: `sudo systemctl enable docker`
Configure the new user to be allowed to manage docker without root: `sudo groupadd docker && sudo usermod -aG docker $USER && newgrp docker`
Configure the new user to be allowed to manage docker without root: `sudo groupadd docker && sudo usermod -aG docker $USER && newgrp docker`
Configure the docker daemon: edit /etc/docker/daemon.json, and add the following JSON (google drive might replace the quotes, so check for that):
``` json
{
        "userns-remap":"default",
        "no-new-privileges": true,
        "live-restore": true,
}
```

- Userns-remap: run docker in it’s own user namespace, close enough to non-root
- No-new-privilages: ensure all docker containers cannot escalate to escape
- Live-restore: allow containers to run while dockerd is down (https://docs.docker.com/config/containers/live-restore/)

Restart docker: `sudo systemctl restart docker`

## OpenSSL
Check if openssl 1.1.1 is installed `openssl version -a`. If not, install it: `sudo sudo apt-get install openssl=1.1.1-1ubuntu2.1~18.04.5`

## Certificates
Before setting up certificates, the dns and iptables need to be configured first. Spool needs certificates for both servers and a certificate authority.

[Creating a Certificate Authority](https://github.com/OPEnSLab-OSU/Spool/wiki/Developers:-Managing-Certificates#creating-a-certificate-authority)

You'll need to [generate production certificates](https://github.com/OPEnSLab-OSU/Spool/wiki/Developers:-Managing-Certificates#generating-production-certificates) for both servers.

If the certificate authority expires, you don’t need to reconfigure all the devices. Instead, generate a new certificate using the same private key and subject. Then the existing client certificates will all verify correctly. See [renewing a certificate authority](https://github.com/OPEnSLab-OSU/Spool/wiki/Developers:-Managing-Certificates#renewing-or-replacing-an-expired-certificate-authority).

## Installing Spool
Start in the home directory of the spool user:
``` bash
sudo su spool
cd ~
```

Create an application folder `mkdir app`

Clone spool from GitHub `git clone https://github.com/OPEnSLab-OSU/Spool.git`


Inside the application folder create another folder called secrets 
```
cd app
mdkir secrets
```
Put your secrets inside `~/app/secrets`. This folder must contain:
A certificate authority `ca.crt`
The signing key for the certificate authority `ca.key`
The password for the MongoDB server in `mongopass.txt`

Check that the docker-compose files (at `~/app/Spool/docker-compose.prod.yml` for client-facing and `~/app/Spool/docker-compose.device.prod.yml` for device facing) point to the correct location of the server SSL certificates.
Update the env file at `~/app/Spool/env`

```
AUTH0_DOMAIN={your auth0 tenant domain}
MONGO_USERNAME={Your mongodb username}
MONGO_ADDRESS={uri address of your mongo db after the @}
```

If you haven't set up an Auth0 tenant yet, read [setting up auth0](https://github.com/OPEnSLab-OSU/Spool/wiki/Developers:-Setting-up-Auth0). If you don't have a MongoDB you can set up a free cluster at https://cloud.mongodb.com/.

## Running Spool

Now you should be ready to run Spool.

To run the user-facing server `docker-compose -f docker-compose.prod.yml up`.
To run the device-facing server `docker-compose -f docker-compose.device.prod.yml up`.

## Continuous Deployment

The docker hub image for eliwinkelman/spool:production is updated automatically when new releases are made to Spool. If you want your servers to automatically start running the most up to date version you can use Watchtower. Watchtower will pull new images from Docker hub and gracefully update running containers. To start Watchtower run
``` bash
docker run -d \
    --name watchtower \
    -v /var/run/docker.sock:/var/run/docker.sock \
    containrrr/watchtower
```