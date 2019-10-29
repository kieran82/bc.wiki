<b>Step 1: </b>Login through ssh connection e.g putty <br />
<b>Step 2: </b>Download the new SSL certificate files. there should be 3 files. A Pem file, and 2 Certificate files. One of the certificates is a bundle file and the is the actual ssl certificate. <br />
Copy the files to a safe location e.g. etc/ssl/certs/verifish <br />
<b>Step 3: </b>Open the console and go to the apache directory (etc/apache2) <br />
<b>Step 4: </b>go to the sites-enabled directory (etc/apache2/sites-enabled) <br />
<b>Step 5: </b>go to the ssl version of the domain file (veri.fish.ssl.conf)  <br />
<b>Step 6: </b>go to bottom of the file and you should see SSLCertificateFile and change the filenames to the new names <br />
 SSLCertificateFile      /etc/ssl/certs/verifish/ssl-cert-verifish.crt <br />
 SSLCertificateKeyFile /etc/ssl/certs/verifish/ssl-cert-verifish.key <br />
 SSLCertificateChainFile /etc/ssl/certs/verifish/gd_bundle-g2-g1.crt  <br />

<b>Step 7: </b>Restart apache  - sudo service apache2 restart <br />

<b>Problems</b> <br />
If this doesn't work then the private key will need to be regenerated.<br />
<b>Step 1: </b>Go to the console and Enter the following command <br />
openssl req -new -newkey rsa:2048 -nodes -keyout server.key -out server.csr <br />
Note: Replace “server” with the domain name you intend to secure.<br />
<b>Step 2: </b>Fill out the relevant details that is on the screen. Once filled out a csr file is generated. <br />
<b>Step 3: </b>On your SSL provider. generate a new private key by uploading the csr and click generate.  <br />
<b>Step 4: </b>Download the new SSL certificate files. and Follow the steps 1-7 again and that should work for you new as the private key matches the ssl certificate.  <br />

<b>Links</b> <br />
https://ie.godaddy.com/help/apache-renew-a-certificate-5347 <br />
https://www.trustzone.com/support/apache-openssl-csr-create/ <br />
https://www.wpbeginner.com/wp-tutorials/how-to-fix-common-ssl-issues-in-wordpress-beginners-guide/ </br>