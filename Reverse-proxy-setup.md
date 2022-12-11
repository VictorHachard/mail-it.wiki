## Nginx

Update the package lists and install Nginx using apt-get:

```bash
sudo apt-get update && sudo apt-get install nginx
```

Create a new file in the `/etc/nginx/sites-available/` directory and add the following content, replacing `<server_name>` with the appropriate server name and `<file_name>` with the name of the file you just created:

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
sudo ln -s /etc/nginx/sites-available/<file_name> /etc/nginx/sites-enabled/<file_name>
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

Once the Nginx service is running, you can access the mail-it application using HTTPS on the <server_name> domain. For example, if your server name is example.com, you can access the application at `https://mail-it.example.com`.
