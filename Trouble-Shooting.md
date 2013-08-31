This page provides a guide to resolving some common problems with installing and using Scoutmaster

# PKIX path building failed

Caused by: javax.mail.MessagingException: javax.net.ssl.SSLException: Connection has been shutdown: javax.net.ssl.SSLHandshakeException: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target

This error can be caused when you are using a self signing certificate for your mail server or any other server which Scoutmaster connects to via SSL.
Essentially it means that the Certificate Authority of the self signed certificate is not available to Scoutmaster.

## Resolution
You need to install the self signed certificate into the java keystore on the Scoutmaster server.

To do this you need to find the .pem file from the remote system.

Once you have the pem file you need to install it. On a ubuntu system you would install it as follows:

First cp the .pem file to the certs directory:

`cp ssl-cert-snakeoil.pem /etc/ssl/certs/ssl-cert-snakeoil.pem`

Now install the key in the key store:

Note: the default java keystore password is 'changeit'

`sudo keytool -import -alias scoutmaster-snakeoil -keystore /etc/ssl/certs/java/cacerts  -file /etc/ssl/certs/ssl-cert-snakeoil.pem`

When keytool ask you to trust the certificate enter 'yes'
After installing the key you MUST restart tomcat for it to pick up the lastest version of the key store.