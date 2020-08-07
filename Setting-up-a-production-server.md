user server: 140.211.166.251
device server: 140.211.166.43
what I’ve learned/remembered about the setup in production

you want a spool user (unix user)
you want to make sure that only the spool user can access authentication keys, run docker, etc. Noah set this up so I’m not exactly sure what he did.
you want to run the application as the spool user.

Cloudflare:
Need to add cloudflare ips to IPTable Accept. I don’t know what else Noah did to the IP Tables. You need to drop connections coming from everywhere else.
See: https://support.cloudflare.com/hc/en-us/articles/201897700-Allowing-Cloudflare-IP-addresses
and: https://stackoverflow.com/questions/62821274/docker-container-accessible-only-via-cloudflare-cdn-selected-ip-ranges

If this is a new server you probably only need to do one or the other, but doing both won't hurt.

Troubleshooting tips:
To ensure it isn’t just a problem with the server/docker, run a python web server on 443 with
sudo python -m SimpleHTTPServer 443 Note: This is NOT secure/good practice so don’t leave it running when you stop troubleshooting

Try to access the server in the browser
If there is no response and no connection message in the terminal, the connecting is probably getting dropped by iptables.

To confirm this, you can list the iptables and how many times each rule has been hit with 
iptables -L -v -n --line-numbers
save what this looks like somewhere
try to connect to the page again
run iptables -L -v -n –line-numbers
again and use a diff checker (e.g. https://www.diffchecker.com/diff) to see what iptable rules were hit when you requested the page.

Certificates:
Before setting up certificates, the dns and iptables need to be configured first.
You’ll want to use certbot to generate ssl certificates for the domain: https://certbot.eff.org/instructions
The Lab’s servers are running Ubuntu 18.04 LTS

Once you create the ssl certificate, you’ll need to modify the permissions on the certificate file so that docker-compose can access it.

 /etc/letsencrypt/live/device.open-sensing.org/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/device.open-sensing.org/privkey.pem

create a crontab task to run certbot renew weekly.

To open/create crontab file
crontab -e

add “@weekly sudo certbot renew”

I’m not 100% sure this will actually succeed so if the cert expires in 3 months it doesn’t work.

Certificate Authority

If the certificate authority expires, you don’t need to reconfigure all the devices. Instead, generate a new certificate using the same private key and subject. Then the existing client certificates will all verify correctly.

Auth0

You need to make sure that Auth0 is configured correctly for both the frontend and the api.

The auth0 configuration for the frontend is stored in src/config.json, the configuration variables for the backend are stored in the env file.