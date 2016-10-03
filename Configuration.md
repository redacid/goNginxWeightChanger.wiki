# Get started
1. Generate ssh keys and upload it to all servers.
2. After install and configure snmpd on all backends.

`apt-get install snmpd`

3. Edit configuration file
4. Run




# Configuration file config.json

```
{
  "backendServers": [
    {
      "name": "tback1:81", //hostname and port
      "ip": "192.168.4.20", // Not used
      "sshPort": 22, //SSH port
      "priority": 1, //Not used
      "defaultWeight": 50, //Not used
      "lastWeight": 60, //Not used
      "state":"dynamic" // State to change in nginx configuration file (dynamic, down, up)
    },
    {
      "name": "tback2:81",
      "ip": "192.168.4.21",
      "sshPort": 22,
      "priority": 2,
      "defaultWeight": 40,
      "lastWeight": 50,
      "state":"up"
    },
    {
      "name": "tback3:81",
      "ip": "192.168.4.22",
      "sshPort": 22,
      "priority": 2,
      "defaultWeight": 40,
      "lastWeight": 50,
      "state":"up"
    }
  ],
  "FrontendServers": [
    {
      "name": "test1", //hostname
      "ip": "192.168.4.20", //Not used
      "sshPort": 22, //SSH port
      "NginxConfFile": "/etc/nginx/conf.d/upstream-web.conf" //path no Nginx configuration file
    },
    {
      "name": "test2",
      "ip": "192.168.4.21",
      "sshPort": 22,
      "NginxConfFile": "/etc/nginx/conf.d/upstream-web.conf"
    },
    {
      "name": "test3",
      "ip": "192.168.4.22",
      "sshPort": 22,
      "NginxConfFile": "/etc/nginx/conf.d/upstream-web.conf"
    }
  ],
  "smtpHostPort": "localhost:25", //SMTP host for sending mail
  "logFile": "/var/log/nginxweight.log", //Logfile
  "nginxReloadCommand": "/etc/init/d/nginx reload", //Nginx reload command
  "percentDynamic": 50, // Percent, used for dynamic backend host state
  "statsCommand": "top -b -n 1 | head -n 20 && iotop -b -n 1 -o", //Stats command
  "emailFrom": "root", //Mail from
  "emailTo": "root" //Mail to

}
```