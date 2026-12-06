# Known issues & fixes

This section is constantly updated with official fixes provided by the Team for specific issues raised by users in our official support channels.

{% hint style="danger" %}
These fixes are only compatible with the latest version of RetroBat, it might brake old versions.
{% endhint %}

## Asking for help: the support file

To ask the RetroBat team for help (Discord, forum), attach a support file to your message. It contains the RetroBat and emulator logs, the configuration files and the system information. Passwords and tokens are masked.

Two ways to create it:

* from RetroBat: **MAIN MENU > SYSTEM SETTINGS > FRONTEND DEVELOPER OPTIONS > CREATE A SUPPORT FILE** (menu shown with the full interface);
* if RetroBat no longer starts: double-click `retrobat-support.exe`, in the `emulationstation` folder of RetroBat. The Explorer then opens on the created file.

The file is created in the `saves` folder, named `retrobat-support-YYYYMMDD-HHMM.zip` (creation date and time). Create it right after the issue, so that the logs contain it.

<div align="left"><figure><img src="../.gitbook/assets/image (848).png" alt=""><figcaption></figcaption></figure></div>

## Clean es\_input file

If your controller settings become messed-up and you need a clean start, here is a `es_input.cfg` file that you can copy in your `retrobat\emulationstation\.emulationstation` folder.

It contains only standard keyboard settings, you will have to perform again your controller configuration.

{% file src="../.gitbook/assets/es_input.cfg" %}

## Graphical issues in RetroBat interface

If you own a GPU that is old and not compatible with latest OpenGL versions, it is possible that some rendering effects will not work and glitch or totally crash RetroBat.

To fix this issue, it is possible to force RetroBat interface to use OpenGL 2.1 compatible renderer.

Open the **retrobat.ini** file that is found in the root folder of your RetroBat installation and set the following value to 1:

<div align="left"><figure><img src="https://i.imgur.com/fqv5SM1.png" alt=""><figcaption></figcaption></figure></div>

Save the file and run RetroBat.

This setting is also available from BatGui:

<div align="left"><figure><img src="https://i.imgur.com/5aJ94sX.png" alt=""><figcaption></figcaption></figure></div>
