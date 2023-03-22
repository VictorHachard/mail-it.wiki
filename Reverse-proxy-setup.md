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

## Cloudflare HTTPS Configuration

1. Sign up for a Cloudflare account at https://www.cloudflare.com/.
2. Add your domain to Cloudflare and update your DNS settings to point to Cloudflare's nameservers.
3. Once your domain is added to Cloudflare, go to the "SSL/TLS" tab and select "Full SSL".
4. Generate a Cloudflare Origin CA certificate for your domain by following the instructions in the Cloudflare dashboard.
5. Install the Cloudflare Origin CA certificate on your server.
6. Once the Cloudflare Origin CA certificate is installed on your server, update your Nginx configuration file `/etc/nginx/sites-available/` directory to include the following content, replacing `<server_name>` with the appropriate server name:

```bash
server {
    listen 80;
    listen [::]:80;

    server_name example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;

    server_name example.com;

    ssl_certificate /path/to/your/domain/certificate.pem;
    ssl_certificate_key /path/to/your/domain/privatekey.pem;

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

#### Add redirect to robots.txt

Additionally redirect to robots.txt to prevent indexing by search engines in the server block:

```bash
server {
    ...
    location = /robots.txt {
        return 200 "User-agent: *\nDisallow: /\n";
    }
    ...
}
```

#### Edit nginx.conf to remove TLS 1.0 and TLS 1.1

Open the nginx.conf file using a text editor. On Ubuntu, the file is typically located at `/etc/nginx/nginx.conf`.

Locate the `ssl_protocols` directive, which controls which SSL/TLS protocols are enabled. By default, it may look like this:

```
ssl_protocols TLSv1 TLSv1.1 TLSv1.2, TLSv1.3;
```

Remove TLSv1 and TLSv1.1 from the list to disable those protocols:

```
ssl_protocols TLSv1.2, TLSv1.3;
```

By removing TLS 1.0 and 1.1, you ensure that your web server is only using the more secure TLS 1.2 and higher protocols. This can help to protect your server and its data from attacks that exploit vulnerabilities in older protocols.

#### Enabling HTTP/2

HTTP/2 is a major revision of the HTTP protocol and offers several performance improvements over HTTP/1.1, such as multiplexing, header compression, and server push.

Make sure you have a version of Nginx that supports HTTP/2. HTTP/2 support was introduced in Nginx 1.9.5, so make sure you have at least that version installed. You can check your version by running:

```bash
nginx -v
```

Edit your Nginx server bloack and add the following line in the http block to enable HTTP/2:

```bash
server {
    ...
    listen 443 ssl http2;
    ...
}
```

The http2 parameter in the listen directive tells Nginx to enable HTTP/2 for that server block.

Reload Nginx for the changes to take effect:

```bash
sudo nginx -s reload
```

Test that HTTP/2 is working by accessing your site with a browser that supports HTTP/2 (such as Chrome or Firefox) and checking the network tab in the developer console. Look for the `Protocol` column, which should show `h2` if HTTP/2 is enabled.

### Check Nginx status

Check the status of the Nginx service by running the following command:

```bash
sudo systemctl status nginx
```

If the service is running, you should see a "active" status in green along with other information.