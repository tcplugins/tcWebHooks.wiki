_Since v1.1, enhanced in v1.2_

tcWebHooks has introduced a REST API which can be installed as an additional plugin. To [download the REST API Plugin see releases](https://github.com/tcplugins/tcWebHooks/releases)

* tcWebHooks v1.1 supports the creation and editing of [[WebHook-Templates|WebHook-Templates-:-An-Introduction]].
* tcWebHooks v1.2 supports the creation and editing of [[Webhook-Parameters|Webhook-Parameters---aka-Custom-Payload-Parameters]].
* Note: It does not yet support editing webhooks.


The base URL for the Templates section of WebHook REST API is `/app/rest/webhooks/templates` and an Administration tab is located at `/admin/admin.html?item=tcWebHooksRestApi`

## Fixing a JAXB jar conflict with the REST API
> :information_source: Note: Since TeamCity 2019.2, this procedure is no longer required.

When the tcWebHooksPlugin-REST-API is first installed, there is a jar conflict with the TeamCity REST API plugin.
 - After the tcWebHooksPlugin-REST-API plugin has been installed and teamcity has restarted
 - Go to the Administration section in teamcity. 
If the conflict is present, there will be a yellow bar at the top warning that **Editing WebHook Templates via the REST API may fail**. 
 - Click the _More info_ link and clean the plugins. 
 - You will then need to restart TeamCity as soon as possible. See [[Fixing-the-REST-API-Jar-Conflict]] for more details.

This process needs to be repeated after each TeamCity upgrade. TeamCity 2017.2 has introduced a way to restart TeamCity from the Adminstration pages, so this process is relatively simple now.

## Docs coming soon
Documentation on using the REST API will be developed in upcoming releases. If you want to have a look at it in use, you can view the requests made by the [[WebHook Templates : Web UI]] in your browser's development console.