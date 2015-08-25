#Installing
tcWebhooks is packaged as a zip file in the normal TeamCity plugin format.

####Download the plugin
Recent downloads are stored on the [[GitHub| https://github.com/tcplugins/tcWebHooks/releases]]. Older releases are on the 
[[tcPlugins download page on Sourceforge|http://sourceforge.net/projects/tcplugins/files/tcWebHooks_plugin/tcWebHooks-beta-releases/]].

Copy the downloaded zip file onto your TeamCity server. There are two ways to accomplish this:
* Upload the plugin using the TeamCity WebUI
 - Go the Adminstration page in TeamCity, click plugins (bottom of left menu).
 - Upload the new plugin zip file. If you have a previous version of the tcWebHooks plugin installed, you can remove it by clicking the name and choosing Delete next to the file name.
 - Restart your Teamcity instance to reload all plugins.

* Copy the plugin to the TeamCity server.
 - Copy the zip file to the .BuildServer/plugins/ folder (directory). Unless you have overridden the default BuildServer directory, it will be $HOME/.BuildServer/plugins/
 - Remove any previous versions of the plugin by deleting the old zip file.
 - Restart your Teamcity instance to reload all plugins.

####Logging
The tcWebHooks plugins logs to teamcity's teamcity-server.log file. When the plugin starts, you should see log entries similar to the messages below.
```
INFO -   jetbrains.buildServer.SERVER - WebHookPayloadManager :: Starting 
INFO -   jetbrains.buildServer.SERVER - WebHookListener :: Starting 
INFO -   jetbrains.buildServer.SERVER - WebHookListener :: Registering 
INFO -   jetbrains.buildServer.SERVER - WebHookProjectSettingsFactory :: Registering 
INFO -   jetbrains.buildServer.SERVER - WebHookPayloadManager :: Registering payload nvpairs with rank of 15 
INFO -   jetbrains.buildServer.SERVER - WebHookPayloadManager :: Registering payload json with rank of 10 
INFO -   jetbrains.buildServer.SERVER - WebHookPayloadManager :: Registering payload tailoredjson with rank of 9 
INFO -   jetbrains.buildServer.SERVER - WebHookPayloadManager :: Registering payload xml with rank of 8 
INFO -   jetbrains.buildServer.SERVER - WebHookPayloadManager :: Registering payload empty with rank of 5 
```
You can obtain further information about tcWebHooks by enabling debug mode in log4j. Please see the TeamCity guide on how to [[adjust teamcity's logging level|https://confluence.jetbrains.com/display/TCD9/TeamCity+Server+Logs]].