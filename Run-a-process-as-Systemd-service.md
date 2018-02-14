What kind of service?
=================
* [System service](#system-service)
  * [Create](#create)
  * [Manage](#manage)
  * [More info](#more-info)
* [User service](#user-service)
  * [Create](#create)
  * [Manage](#manage)
  * [More info](#more-info)


# System service
## Create
Create your service file in `/etc/systemd/system/my-uber-service.service`.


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

## Manage
`journalctl -u <service-name>.service`

## More info
**[Digitalocean explains systemd very good with examples](https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files)**
**[Manpage - systemd](https://www.freedesktop.org/software/systemd/man/systemd.service.html)**

# User service
If you don’t have permission to run a system service or if your service is dependent on a user session or it is just necessary to be run if a user is logged in, then a user service is appropriate. 


A user service is run once per user. If you log in as a user local and over ssh, there will only be one service running.

Start by create your service file in `~/.config/systemd/user/my-uber-user-service.service`.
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

## Manage


## More info

**[Wiki.archlinux.org is a great resource](https://wiki.archlinux.org/index.php/Systemd/User)**
