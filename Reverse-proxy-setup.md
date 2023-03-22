## Nginx

### Base Setup

Update the package lists and install Nginx using apt-get:

```bash
sudo apt-get update && sudo apt-get install nginx -y
```

Create the `mail-it` file in the `/etc/nginx/sites-available/` directory:

```bash
sudo touch /etc/nginx/sites-available/mail-it
```

Add the following content to the `mail-it` file, replacing `<server_name>` with the appropriate server name:

```bash
server {
    listen 80;
    listen [::]:80;

    server_name <server_name>;

    location / {
        proxy_pass http://localhost:5686/;
    }
}
```

Create a symbolic link to the `/etc/nginx/sites-enabled/` directory:

```bash
sudo ln -s /etc/nginx/sites-available/mail-it /etc/nginx/sites-enabled/mail-it
```

After modifying the configuration file, run the following command to reload Nginx:

```bash
sudo nginx -s reload
```

Once the Nginx service is running, you can access the mail-it application using HTTP on the <server_name> domain. For example, if your server name is example.com, you can access the application at `http://mail-it.example.com`.

### Enable HTTPS with Let's Encrypt

To enable HTTPS with Let's Encrypt, you can use the certbot tool. First, install certbot using the following command:

```bash
sudo apt-get update && sudo apt-get install certbot python3-certbot-nginx -y
```

After installation, run the following command to obtain and install a certificate for your domain, replace <server_name> with the appropriate server name:

```bash
sudo certbot --nginx -d <server_name>
```

Certbot will automatically configure Nginx to use HTTPS and will obtain and install a certificate for your domain.

After the certificate is installed, you can modify the mail-it Nginx configuration file to redirect HTTP traffic to HTTPS. Modify the mail-it file in the `/etc/nginx/sites-available/` directory to include the following content, replacing `<server_name>` with the appropriate server name:

```bash
server {
    listen 80;
    listen [::]:80;

    server_name <server_name>;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name <server_name>;

    ssl_certificate /etc/letsencrypt/live/<server_name>/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/<server_name>/privkey.pem;

    location / {
        proxy_pass http://localhost:5686/;
    }
}
```

After modifying the configuration file, run the following command to reload Nginx:

```bash
sudo nginx -s reload
```

Once the Nginx service is running, you can access the mail-it application using HTTPS on the `<server_name>` domain. For example, if your server name is example.com, you can access the application at `https://mail-it.example.com`.

### Optional

Additionally redirect to robots.txt to prevent indexing by search engines:

```bash
location = /robots.txt {
    return 200 "User-agent: *\nDisallow: /\n";
}
```

### Check Nginx status

Check the status of the Nginx service by running the following command:

```bash
sudo systemctl status nginx
```

If the service is running, you should see a "active" status in green along with other information.