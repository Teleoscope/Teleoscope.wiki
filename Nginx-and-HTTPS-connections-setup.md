# Before starting
This instruction is experimented based on an FQDN (Fully Qualified Domain Name) bought from GoDaddy and an AWS EC2 instance that runs Ubuntu 20.04. It should work with domain names bought from other domain registrars.
# Configure DNS service
1. Go to the website of the domain registrar that you choose (e.g. Domain People).
2. Navigate to the DNS record management page.
3. Find the DNS record that has the domain name (e.g. teleoscope.ca), make sure it has a type of A and the value of the record is the “Public IPv4 address” of your EC2 instance (where the Next.js app and Flask app lives).
4. Create a new DNS record with a type of A, a name of [subdomain].teleoscope.ca (e.g. auth.teleoscope.ca), and a value of the same “Public IPv4 address” as above.
5. If you are doing wildcard subdomains, you can create another record with type A, name *.teleoscope.ca, and value the same as above. This won’t conflict with the auth.teleoscope.ca since specific subdomains will be dealt with first.
6. To check if the modification is applied, run command:\
`dig teleoscope.ca`\
and command:\
`dig auth.teleoscope.ca`\
If the ANSWER SECTION of the response shows a record with type A, the name is teleoscope.ca and auth.teleoscope.ca separately, and the value is the desired “Public IPv4 address”, the modification is done. Otherwise, you might need to wait a while.
* **NOTE:** the newly added records usually need less than 1 hour to work, sometimes it can take longer.


# Install and configure Nginx
## Installation of Nginx
1. SSH into your EC2 instance. If you don’t know how to do it, please see [this](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html).
2. Make sure you are in the home directory.
3. To update the packages, run command:\
`sudo apt-get update`
4. To install Nginx, run command:\
`sudo apt-get install nginx`
5. To check if Nginx is correctly installed, run command:\
`sudo service nginx restart`\
Then, in your browser, go to http://teleoscope.ca. If a simple page with large bold text saying "Welcome to nginx!", the installation is successful.

## Configuration of Nginx
1. To create an Nginx configuration file for teleoscope.ca (where the users accessing our Next.js app), run command (of course you can use any text editor that you like!):\
`sudo vim /etc/nginx/sites-available/teleoscope.ca`
2. To let Nginx handle the HTTP connection that wants to access teleoscope.ca pass it to our Next.js port, copy and paste the following text into the document:\
server {\
&nbsp;&nbsp;`listen 80;`\
&nbsp;&nbsp;`server_name teleoscope.ca;`\
&nbsp;&nbsp;`location / {`\
&nbsp;&nbsp;&nbsp;&nbsp;`proxy_pass http://127.0.0.1:3000;`\
&nbsp;&nbsp;`}`\
`}`
3. In case you don’t know how to save and exit, type:\
`:w`\
and hit the “Enter” key to write to the file, then type:\
`:q`\
and hit the “Enter” key to quit editing.
4. To create an Nginx configuration file for auth.teleoscope.ca (where the users access our Flask app), run command (of course you can use any text editor that you like!):\
`sudo vim /etc/nginx/sites-available/auth.teleoscope.ca`
5. To let Nginx handle the HTTP connection that wants to access auth.teleoscope.ca pass it to our Flask port, copy and paste the following text into the document:\
`server {`\
&nbsp;&nbsp;`listen 80;`\
&nbsp;&nbsp;`server_name auth.teleoscope.ca;`\
&nbsp;&nbsp;`location / {`\
&nbsp;&nbsp;&nbsp;&nbsp;`proxy_pass http://127.0.0.1:5000;`\
&nbsp;&nbsp;`}`\
`}`
6. Save the file and exit.
7. To create symbolic links for the configuration files in the /etc/nginx/sites-enabled directory, run command:\
`sudo ln -s /etc/nginx/sites-available/teleoscope.ca /etc/nginx/sites-enabled/teleoscope.ca`\
and command:\
`sudo ln -s /etc/nginx/sites-available/auth.teleoscope.ca /etc/nginx/sites-enabled/auth.teleoscope.ca`
8. To check if the configuration is successful, start the Next.js app, then run command:\
`sudo service nginx restart`\
Then, in your browser, go to http://teleoscope.ca. If the app is functioning as usual, the configuration is successful.
* **NOTE:** The HTTPS port (port 443) is not handled yet because the Certbot will handle the configuration after certificates are requested.


# Install Certbot and request certificates
## Install Certbot
1. Make sure that you are on the home directory.
2. To install Certbot, run command:\
`sudo apt-get install certbot`
3. To install a Certbot plugin that is used to obtain and manage SSL/TLS certificates for websites running on Nginx web servers using Python, run command:\
`sudo apt-get install python-certbot-nginx`
## Request certificates
1. To request certificates for both websites (teleoscope.ca and auth.teleoscope.ca), run command:\
`sudo certbot --nginx -d teleoscope.ca -d auth.teleoscope.ca`\
Then you need to follow the instructions on the terminal to fill in some information.
* **NOTE:** If the AWS EC2 instance is shut down and then restarted, and the public IP address is changed, new certificates need to be requested.


# Check and finish
1. To restart Nginx, run command:\
`sudo service nginx restart`
2. Start the Next.js app and the Flask app.
3. In your browser, go to https://teleoscope.ca to see if it works.


# Credits
1. https://medium.com/arcadia-technologies/hosting-multiple-apps-on-an-ubuntu-machine-with-nginx-ca87800a755f
2. https://youtu.be/IwWQG6lEdQQ
3. https://www.nginx.com/blog/using-free-ssltls-certificates-from-lets-encrypt-with-nginx/