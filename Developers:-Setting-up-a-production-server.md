This page provides a rough outline of how to set up a production instance of Spool. There are many ways to do this, and different users might have different needs that OPEnS lab (more security, less security, heavier traffic capabilities, etc.) that suggest different configurations.

## Resources 

To set up a production instance of Spool you need two servers with unique public IP addresses. If you only have one server with a public-facing IP address you could try using an nginx proxy on it for two different domains/subdomains. This page does not describe how to do that or configure certificates to work with that.
You'll also want a Cloudflare (or other web application firewall) account and a domain/subdomain name with domain name service pointed at each of your servers (this can be done in Cloudflare).

This page assumes that you are running Ubuntu 18.04 LTS on the server.

## Unix Users
You want a spool user (unix user) and user group. You want to make sure that only the spool user can access authentication keys, run docker, etc. Noah set this up so I’m not exactly sure what he did. When you run the application you'll want to run it as the spool user.

## Cloudflare
If you are using Cloudflare as a WAF you'll need to configure the servers IP tables to accept the Cloudflare IPs but no others.
See [this page](https://support.cloudflare.com/hc/en-us/articles/201897700-Allowing-Cloudflare-IP-addresses) from Cloudflare. You'll also need to make sure there is a rule in your ACCEPT iptable rules which drops all other connections. It is also possible to configure the docker iptable rules to only traffic coming from the Cloudflare domains. For more information on doing this see [here](https://stackoverflow.com/questions/62821274/docker-container-accessible-only-via-cloudflare-cdn-selected-ip-ranges). It's a good idea to run a test server to check if your iptables are set up correctly. You should be able to access it through the domain (since it is being proxied by Cloudflare) but not directly with the public-facing IP Address.

### Troubleshooting Cloudflare iptables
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

### Persisting iptables

By default, iptables are reset whenever the machine restarts. We don't want this to happen because it will break our setup. To save the iptables, install iptables persistent.

``` bash
apt-get install iptables-persistent
```

Any current rules will be saved to `/etc/iptables/rules.v4` (for IPv4 rules).
If you update the rules and want to save them, run
``` bash
iptables-save > /etc/iptables/rules.v4
```

This command may not work for you unless you are running it as the root user. If it fails because of a permission denied error, run `su sudu` and try again. Make sure to switch back to your user after doing this.

## Certificates

Before setting up certificates, the dns and iptables need to be configured first. Spool needs certificates for both servers and a certificate authority.

[Creating a Certificate Authority](https://github.com/OPEnSLab-OSU/Spool/wiki/Developers:-Managing-Certificates#creating-a-certificate-authority)

You'll need to [generate production certificates](https://github.com/OPEnSLab-OSU/Spool/wiki/Developers:-Managing-Certificates#generating-production-certificates) for both servers.

If the certificate authority expires, you don’t need to reconfigure all the devices. Instead, generate a new certificate using the same private key and subject. Then the existing client certificates will all verify correctly. See [renewing a certificate authority](https://github.com/OPEnSLab-OSU/Spool/wiki/Developers:-Managing-Certificates#renewing-or-replacing-an-expired-certificate-authority).