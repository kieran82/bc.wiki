# Add a New SSL **Certificate**

**Step 1\:** Login through ssh connection e.g putty or Linux terminal

**Step 2\:** Download the new SSL certificate files. There should be 3 files. A Pem file, and 2 Certificate files. One of the certificates is a bundle file and the is the actual SSL certificate.

Copy the files to a safe location e.g. etc/ssl/certs/verifish.

**Step 3\:** Open the console and go to the apache directory (etc/apache2)

**Step 4\:** Go to the sites-enabled directory (etc/apache2/sites-enabled)

**Step 5\:** Go to the SSL version of the domain file (veri.fish.ssl.conf)

**Step 6\:** Go to the bottom of the file and you should see `SSLCertificateFile` and change the filenames to the new names

 `SSLCertificateFile      /etc/ssl/certs/verifish/ssl-cert-verifish.crt`
 `SSLCertificateKeyFile /etc/ssl/certs/verifish/ssl-cert-verifish.key`
 `SSLCertificateChainFile /etc/ssl/certs/verifish/gd_bundle-g2-g1.crt`

**Step 7\:** Restart apache  - `sudo service apache2 restart`

***

## Problems

If this doesn't work then the private key will need to be regenerated.

**Step 1\:** Go to the console and Enter the following command

`openssl req -new -newkey rsa:2048 -nodes -keyout server.key -out server.csr`

**Note\:** Replace “server” with the domain name you intend to secure.

**Step 2\:** Fill out the relevant details that is on the screen. Once filled out a csr file is generated.

**Step 3\:** On your SSL provider, generate a new private key by uploading the csr and click generate.

**Step 4\:** Download the new SSL certificate files. Follow the steps 1-7 again and that should work for you now as the private key matches the SSL certificate.

**Links**

[GoDaddy](https://ie.godaddy.com/help/apache-renew-a-certificate-5347)

[Trust Zone](https://www.trustzone.com/support/apache-openssl-csr-create/)

[Wordpress Help Guide](https://www.wpbeginner.com/wp-tutorials/how-to-fix-common-ssl-issues-in-wordpress-beginners-guide/)
