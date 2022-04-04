## [Install nginx]()

On ubuntu
``` shell
sudo apt-get update
sudo apt-get install nginx
```

## [Check Status of nginx]()
``` shell
sudo systemctl status nginx
```

## [Config file]()
``` shell
sudo nano /etc/nginx/nginx.conf
```

## [Check your configuration file]()
* Check syntax after any change
``` shell
sudo nginx -t
```

## [Enable/Disable nginx]()
``` shell
sudo systemctl enable nginx
```
``` shell
sudo systemctl disable nginx
```

## [Stop/Start/Restart/Reload nginx]()
``` shell
sudo systemctl stop nginx
```
``` shell
sudo systemctl start nginx
```
``` shell
sudo systemctl restart nginx
```
``` shell
sudo systemctl reload nginx
```

## [nginx Files and Directories]()

* Content
  `/var/www/html`

* Server Configuration
  <br />`/etc/nginx/`
  <br />`/etc/nginx/nginx.conf`
  <br />`/etc/nginx/sites-available/default`
  <br />`/etc/nginx/sites-enabled/`

* Server logs
  <br />`/var/log/nginx/access.log` Any web request is recorded
  <br />`/var/log/nginx/error.log` 
  <br />nginx process's systemd logs:
  ``` shell
  sudo journalctl -u nginx
  ```
