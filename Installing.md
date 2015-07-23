#Installing
tcWebhooks is packaged as a zip file in the normal TeamCity plugin format.

####Download the plugin
Downloads are (currently) stored on the [[tcPlugins download page on Sourceforge|http://sourceforge.net/projects/tcplugins/files/tcWebHooks_plugin/tcWebHooks-beta-releases/]]
Copy the downloaded zip file onto your TeamCity server. There are two ways to accomplish this:
* Upload the plugin using the TeamCity WebUI
 - Go the Adminstration page in TeamCity, click plugins (bottom of left menu).
 - Upload the new plugin zip file. If you have a previous version of the tcWebHooks plugin installed, you can remove it by clicking the name and choosing Delete next to the file name.
 - Restart your Teamcity instance to reload all plugins.

* Copy the plugin to the TeamCity server.
 - Copy the zip file to the .BuildServer/plugins/ folder (directory). Unless you have overridden the default BuildServer directory, it will be $HOME/.BuildServer/plugins/
 - Remove any previous versions of the plugin by deleting the old zip file.
 - Restart your Teamcity instance to reload all plugins.

