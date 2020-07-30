Except for the Spool server production certificates, all Spool certificates are generated using OpenSSL. OpenSSL comes preinstalled on Mac OS X and many Linux Distros. If you are using Windows, OpenSSL is included in Git for Windows (see [here](https://stackoverflow.com/questions/50625283/how-to-install-openssl-in-windows-10)) or you can find unofficial binaries on the [OpenSSL wiki](https://wiki.openssl.org/index.php/Binaries).

# Generating server certificates

## Development

The spool install script will automatically generate the required development certificates for you. See Getting Started.
If for some reason you lost your secrets folder, run ```source Spool/setup/Generate-Certificates.sh``` in the `Spool_Application` directory to generate new ones.

# Adding certificate to Loom

In order to use Spool with Loom, you must update Loom's SSL trust anchors to include the Spool Certificate Authority certificate. OPEnS Lab's production Spool certificate authority will be included by default in the loom SSL trust anchors.

### Local Testing

If you are testing a local configuration of Spool, a new trust anchors file can be generated.
Make sure that SSLClient and python3 are installed and then run the following command:

```python3 my/path/to/SSLClient/tools/pycert_bearssl/pycert_bearssl.py convert -c TAs -l TAs_NUM -s my/path/to/Spool_Application/secrets/ca.crt -n my/path/to/Spool_Application/secrets/ca.crt```

This will create a `certificates.h` file in your working directory. Copy the contents of this file into `loom/src/InternetPlats/TrustAnchors.h`. Do NOT commit this file to git.

### Non-OPEnS Spool Deployments
If you have your own production Spool deployment and want to enable your Loom devices to connect, you can use [this user friendly tool](https://openslab-osu.github.io/bearssl-certificate-utility/) to generate a `TrustAnchors.h` file for Loom. You just need to add the domain for your Spool instance in the list of domains.

# Generating a Certificate Authority

# Troubleshooting existing certificates
