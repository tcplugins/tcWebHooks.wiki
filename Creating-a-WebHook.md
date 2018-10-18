Go to any Build page (not build result page) or Project page, and click the Webhooks tab.

![Screenshot : Choose WebHooks Tab](https://github.com/tcplugins/tcWebHooks/blob/master/docs/images/Screenshot_AddWebHook_01_ViewBuilds.png?raw=true)

Click the "Add/Edit project/build Webhooks" link at the relevant project or build level.
![Screenshot : WebHooks Tab](https://github.com/tcplugins/tcWebHooks/blob/master/docs/images/Screenshot_AddWebHook_02_ChooseWhichProject.png?raw=true)

From this screen, you can view and edit existing webhooks, or create a new one.
![Click to create a WebHook](https://github.com/tcplugins/tcWebHooks/blob/master/docs/images/Screenshot_AddWebHook_03_ClickCreate.png?raw=true)

Enter a URL to POST to, choose a Format and select the build events to trigger this webhook.
![Enter](https://github.com/tcplugins/tcWebHooks/blob/master/docs/images/Screenshot_AddWebHook_04_ConfigureUrlFormatAndEvents.png?raw=true)

Choose whether this webhook applies to all builds in a project, all builds in current and subprojects or specific builds only.
![Select which project or builds to execute from](https://github.com/tcplugins/tcWebHooks/blob/master/docs/images/Screenshot_AddWebHook_05_SelectProjectsAndBuilds.png?raw=true)

Add Basic Authentication credentials if required.
![Configure Authentication (if required)](https://github.com/tcplugins/tcWebHooks/blob/master/docs/images/Screenshot_AddWebHook_06_Authentication.png?raw=true)
For more information about this setting, please see [[Enabling-Authentication]].

![Preview the output if you want to](https://github.com/tcplugins/tcWebHooks/blob/master/docs/images/Screenshot_EditWebHook_04_PreviewPayloadContent.png?raw=true)