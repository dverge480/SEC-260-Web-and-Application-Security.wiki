# Creating a Simple Webpage

This guide will walk you through creating an index.html file using vi and restarting the Apache web server on Rocky Linux.

Step 1: Open vi to Create the File

Open a terminal and run:

sudo vi /var/www/html/index.html

This is the default web root for Apache on Rocky Linux.

Step 2: Add HTML Content in vi

Inside vi:

1. Press i to enter insert mode.
2. Type the following HTML content:

``` <!DOCTYPE html>
<html>
<head>
    <title>Welcome</title>
</head>
<body>
    <h1>This is your webpage!</h1>
</body>
</html>
```
3. Press Esc to exit insert mode.
4. Type :wq and press Enter to write and quit.

Step 3: Restart the Apache Web Service

Run the following command to restart the Apache service:

sudo systemctl restart httpd

If the service isn't running, you can start it with:

sudo systemctl start httpd

To enable Apache to start automatically on boot:

sudo systemctl enable httpd

Step 4: Test the Web Page

Open a web browser and go to:

http://<your-server-ip>/ (http://10.0.17.28/)

You should see the contents of your index.html file displayed.

