Systemd user services:

.config/systemd/user/monitor-hotplug.service
```
[Unit]
Description=Detect and configure displays
Requires=panel.service
Before=panel.service

[Service]
Type=oneshot
ExecStart=/home/kg/.scripts/monitor.sh
ExecStart=/home/kg/.scripts/monitor.sh workspaces
```

.config/systemd/user/panel.service

```
[Unit]
Description=Starts lemonbar panel
After=monitor-hotplug.service

[Service]
ExecStartPre=-/bin/pkill -x panel
ExecStart=/home/kg/.scripts/panel/panel
Environment=DISPLAY=:0
Type=simple
```