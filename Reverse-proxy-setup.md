## Nginx

Update the package lists and install Nginx using apt-get:

```bash
sudo apt-get update && sudo apt-get install nginx
```

Create the `mail-it` file in the `/etc/nginx/sites-available/` directory:

```bash
sudo touch /etc/nginx/sites-available/mail-it
```

Add the following content to the `mail-it` file, replacing `<server_name>` with the appropriate server name:

```bash
server {
    listen 80;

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

Restart the Nginx web server to activate the changes:

```bash
sudo nginx -s reload
```

Check the status of the Nginx service by running the following command:

```bash
sudo systemctl status nginx
```

If the service is running, you should see a "active" status in green along with other information.

Once the Nginx service is running, you can access the mail-it application using HTTP on the <server_name> domain. For example, if your server name is example.com, you can access the application at `http://mail-it.example.com`.
