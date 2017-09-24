***
In the settings section of EVNotify you have the possibility to customize everything for your needs.
There are many things you can adjust, so in this page only the basics will be shown. Detailed information about specific topics will be explained separately in this wiki.
You have to set up a few things on the first start before you can use EVNotify. After that, you will only visit the settings page again if you want to change something.

***
![settings page](https://evnotify.de/img/Screenshot_2017-09-24-16-35-54.png)

_The settings page - account and notifications_

### Account and Notification settings:
Your EVNotify account is identified by your "AKey". This is your personal identification key which will be used to link multiple devices together to your account.
You should note it down somewhere.
You can change your AKey to an existing one - but this will be explained later in this section.
You can also change your password with the button next to your AKey. Please consider using a strong password for your own safety.
In the dropdown list below you can switch the language.
After that, you will find the notification section. Here you can adjust the settings how and when you will be notified about the state of charge.
You can have multiple active notification ways to be notified. The first field allows you to enter an e-mail address. It gives you the possibility to be notified if the desired state of charge has been reached. The preset state of charge can be adjusted at any time to your needs with the slider.
The push notification is currently not implemented yet.
The telegram notification will be explained separately in this wiki.

***

![settings page](https://evnotify.de/img/Screenshot_2017-09-24-16-36-06.png)

_The settings page - system_

### System settings:
Before EVNotify can work, you will need to specify the OBD2-Dongle. You can specify it within the first selection in the system section. Select the Bluetooth dongle. If it is not listed there, ensure that you have enabled Bluetooth and followed these [first-time steps](https://github.com/GPlay97/EVNotify/wiki/Preparation).
In the next dropdown list, you can select your desired polling interval. The polling interval declares how often (at which interval) EVNotify checks the state of charge. Short polling intervals lead to higher power consumption on the device (e.g. phone) but will bring the most reliable and fastest results.
The next list, the automatic synchronization, allows you to fetch the current state of charge from any other linked device (or even directly with telegram!). This is a separate interval, independent from the polling interval. The automatic synchronization will be explained further separated within this wiki.

***

### Save the settings
After you've set all your desired settings, you'll need to save them. Click the button on the very bottom of the page. You will then be prompted to enter your password for security reasons. Your settings are then saved and you can start using EVNotify!

***

### But..
There is more. You can find two icons on the very top left.

![switch account](https://evnotify.de/img/Screenshot_2017-09-24-16-36-22.png)

_The settings page - switch account_

### Switch account
With the first icon, you can switch your account, as mentioned before. Just enter the AKey you want to use instead to change your current one. To verify that you are the account owner, you'll need to enter the credentials. With this, you can link multiple devices together to your account.

***

![apply settings](https://evnotify.de/img/Screenshot_2017-09-24-16-36-39.png)

_The settings page - apply settings_

### Apply settings
If you've linked multiple devices to your account, you may want to fetch and synchronize the settings to all of the other devices. The second icon allows you to even get or set the current settings on the device to be set for all other linked devices. To set and save the settings for other devices, press the icon and select "set settings". To fetch the settings which are registered to the account, press "get settings" to overwrite your currently saved settings with the registered settings for your account. Please have in mind that this can overwrite your settings.