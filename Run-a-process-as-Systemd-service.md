Create your service config file in `/etc/systemd/system/my-uber-service.service`.


```
# Comment
[Unit]
Description=<Description of my service.>
After=multi-user.target

[Service]
Type=simple
WorkingDirectory=<Directory from which the process is running from>
ExecStart=<Command that starts the process>
Restart=on-failure
User=<The user which the process should be running as.>
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=<What the service should be identified by in syslogs>

[Install]
WantedBy=multi-user.target
```
#### [Unit]
- After - Which runlevel the process should have. [More info](https://wiki.archlinux.org/index.php/systemd#Targets)
#### [Service]
- Type - _simple_=Run as a simple normal service.
- Restart - _on-failure_=Restart if process exits with error exit code. [Alternatives](https://www.freedesktop.org/software/systemd/man/systemd.service.html#Restart=)
- StandardOutput/StandardError - [Alternatives](https://www.freedesktop.org/software/systemd/man/systemd.exec.html#StandardOutput=)
## [More info](https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files)
## [More info 2](https://www.freedesktop.org/software/systemd/man/systemd.service.html)