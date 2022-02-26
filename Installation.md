The installation of PfaKSys consists of multiple steps.

## 1. Get source code

First you need to download the most current version of PfaKSys. You can do this by heading to the ["Releases" section](https://github.com/Nuhser/PfaKSys/releases) of this GitHub repository and select the latest release.

## 2. Prepare your server

You need to install Python (3.10 or higher) and Nginx to use PfaKSys. If you have an older version of Python installed you can view this [tutorial](https://cloudbytes.dev/snippets/upgrade-python-to-latest-version-on-ubuntu-linux) to see how to upgrade. Furthermore make sure that port `80` or `443` depending on your URL-scheme is open in your server's firewall.

### 2.1 PfaKSys-user

Next create a new user named **pfaksys** by using

```
adduser pfaksys
```

and grant him superuser privileges by using

```
usermod -aG sudo pfaksys
```

Then switch to the user using

```
su pfaksys
```

### 2.2 Python preparation

Unzip and upload the downloaded release the a location of your choosing and make sure the PfaKSys-user has the rights to access it.
If you haven't installed PIP yet, use

```
sudo apt install python3-pip
```

to do this. (Your package manager may use a slightly different command.) Next install the _virtualenv_ module with

```
pip3 install virtualenv
```

Now create a virtual environment for PfaKSys and activate it by switching to your pfaksys-directory and using

```
virtualenv ENV
source ENV/bin/activate
```

All the python modules used in PfaKSys should be contained in the `REQUIREMENTS.txt`. Install them with

```
pip3 install -r REQUIREMENTS.txt
```

You can deactivate the virtual environment now by using

```
deactivate
```

and switch back to your root user with `Ctrl + D`.

### 2.3 Nginx

You can install Nginx by using

```
sudo apt install nginx
```

Next you need to setup Nginx for PfaKSys with

```
sudo nano /etc/nginx/sites-enabled/pfaksys
```

and add the following config

```nginx
server {
    listen <PORT>;
    server_name <URL>;

    ssl_certificate <CERT-PATH>;
    ssl_certificate_key <KEY-PATH>;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Replace `<PORT>` with your server port. This should be `80` if you are using **HTTP** or `443 ssl` if you're using **HTTPS**.<br>
Replace `<URL>` with your URL (e.g. _www.my-pfaksys.com_).<br>
If you are using SSL encryption set the paths of the certificate and private key file in `<CERT-PATH>` and `<KEY-PATH>`. Otherwise you can delete those two line. Those files would typically be stored in the `/etc/ssl/certs/` and `/etc/ssl/private/` folders on your machine.

Next unlink the default site of Nginx and link your own by using

```
sudo unlink /etc/nginx/sites-enabled/default
sudo ln -s /etc/nginx/sites-available/pfaksys /etc/nginx/sites-enabled
```

In order for the file uploads of PfaKSys to work you need a the following line to Nginx's configuration `/etc/nginx/nginx.conf` inside the `http`-block

```
client_max_body_size 8M;
```

This allows uploads with up to 8 MB in size.

Thats it for Nginx. You need to restart it now with

```
sudo systemctl restart nginx
```

### 2.4 Gunicorn

For the connection between the python code and Nginx you need to install Gunicorn. You can do this by activating the virtual environment created above and using

```
pip3 install gunicorn
```

You can deactivate the environment again. Now you can create your own PfaKSys-service with

```
sudo nano /etc/systemd/system/pfaksys.service
```

and entering the following text

```service
[Unit]
Description=A Gunicorn service to serve PfaKSys
After=network.target

[Service]
User=pfaksys
Group=www-data
WorkingDirectory=<PFAKSYS-DIR>
Environment="PATH=<PFAKSYS-DIR>/ENV/bin"
ExecStart=<PFAKSYS-DIR>/ENV/bin/gunicorn --workers 3 run:app

[Install]
WantedBy=multi-user.target
```

Replace `<PFAKSYS-DIR>` with your directory (e.g. `/home/pfaksyss/pfaksys`). The number of workers should be the number of CPU cores of your server multiplied by 2 plus 1 (e.g. **1** CPU core: **1**\*2+1=**3**).

## 3. Configure PfaKSys

The PfaKSys directory contains the file `.custom_config.json` looking like this:

```json
{
    "MAIL_PASSWORD": "",
    "MAIL_USERNAME": "",
    "SECRET_KEY": "",
    "URL_SCHEME": "http"
}
```

Its located under `PfaKSys/config/` and should be everything you need to configure in terms of PfaKSys. Rename it by removing the period at the beginning or copy it to a new file named `custom_config.json`. Then set your configureation as follows:

- Set the password and username of the mail account you want to use when sending mails from PfaKSys.
- Generate your personal secret key and paste it in. You can do this by opening a python terminal and use

```python
import secrets
secrets.token_hex(32)
```

- If you want to use SSL encryption replace the `http` in `URL_SCHEME` with `https`.

The rest of the settings can be changed later inside the _System Settings_ when using PfaKSys.

## 4. Start your server

If everything worked as expected you can start your server now by using

```
sudo systemctl start pfaksys
sudo systemctl enable pfaksys
```

and check its status with

```
sudo systemctl status pfaksys
```

## (5. Configure cron)

You should automatically start the PfaKSys-server when starting/rebooting your server by setting up cron using

```
crontab -e
```

and pasting in

```crontab
@reboot systemctl start nginx
@reboot systemctl start pfaksys
```

That way PfaKSys doesn't need to be turned on every time your server restarts.

----

That should be all. 🥳<br>
If you get stuck or have any questions contact us or check out the [forum](https://github.com/Nuhser/PfaKSys/discussions).