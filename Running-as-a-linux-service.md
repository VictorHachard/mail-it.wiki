# Running as a linux service

Create the `mail-it.service` file in the `/etc/systemd/system/` directory:

```bash
touch /etc/systemd/system/mail-it.service
```

Add the following content to the `mail-it.service` file, replacing `<user_name>` and `<version>` with the appropriate user name and version:

```bash
[Unit]
Description=mail-it
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
Restart=always
RestartSec=1
User=<user_name>
ExecStart=/opt/mail-it/mail-it-<version>.jar

[Install]
WantedBy=multi-user.target
```

Enable the `mail-it` service and start it immediately:

```bash
systemctl enable --now mail-it.service
```

Check the status of the `mail-it` service by running the following command:

```bash
systemctl status mail-it.service
```

If the service is running, you should see a "active" status in green along with other information.