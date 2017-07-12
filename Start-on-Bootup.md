Go to project folder and make `homepi` script globally available:

```
npm link
```

Create service file:

```bash
sudo nano /etc/systemd/system/homepi.service
```

Paste the code:

```
[Unit]
Description=Home Automation with Node Js
After=syslog.target network-online.target

[Service]
Type=simple
User=homepi
ExecStart=/usr/local/bin/homepi
Restart=on-failure
RestartSec=10
KillMode=process

[Install]
WantedBy=multi-user.target
```

Reload services:

```bash
sudo systemctl daemon-reload
```

Enable and start the service

```bash
sudo systemctl enable homepi
sudo systemctl start homepi
systemctl status homepi
```

Reboot.