This part of the admin-only system settings is used to connect PfaKSys to a mail service of your choosing. The service is then used when sending mails from PfaKSys (e.g. when users reset their passwords).

Set the **server address**, **port number**, **SSL** and **TLS** settings to the values provided by your mail service. The address in the **Mail Sender Address** field will be shown as the sender when receiving a mail from PfaKSys. If left empty PfaKSys will try to use the login name of the mail account.

The **login name** and **password** aren't set inside these settings. You have to add them in to the `custom_config.json`. For more information on that view the [installation section](https://github.com/Nuhser/PfaKSys/wiki/Installation#3-configure-pfaksys) of the wiki.

![image](https://user-images.githubusercontent.com/23124916/155890019-4d1c0aea-61bb-4a3f-80cf-1e9df80ab82a.png)
