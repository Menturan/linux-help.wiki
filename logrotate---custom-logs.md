Create a file in `/etc/logrotate.d/my-log-conf` and paste the following. Modify for your needs.
```
/custom_location/logs/*.log {
  notifempty
  daily
  rotate 14
  missingok
  compress
  size 2M
}
```
- notifempty - Wont rotate logs if empty.
- daily - Rotates logs daily.
- rotate _\<N\>_ - How many rotates to keep logs. After N rotates, oldest logs will be deleted.
- missingok - Don't raise error if there are no log files.
- compress - Compress logs when rotating.
- size _\<N\>k\/M_ - Rotate only if logs is equal or bigger. k=kilobytes, M=megabytes.

### Debug
The following command will debug your settings and doesn’t actually do anything. It will output how it interpret you settings.

`logrotate -d /etc/logrotate.d/my-log-conf`
### Run immediately
`logrotate -f /etc/logrotate.d/my-log-conf`

## [Additional settings and info...](http://man7.org/linux/man-pages/man5/logrotate.conf.5.html)