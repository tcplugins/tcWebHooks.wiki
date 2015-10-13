tcWebHooks can post messages into a new thread on Flowdock. A new thread is created for each build type and branch combination.

**To use this integration, you must be running version  	
v1.1-alpha3.50.100 (or later) of the tcWebHooks plugin, which was still in Alpha at the time of writing.**

![Screenshot of Flowdock output from template](https://raw.githubusercontent.com/tcplugins/tcWebHooks/custom-templates/tcwebhooks-core/src/docs/screenshots/tcwebhooks-Flowdock_example_output.png)

### Creating an account for tcWebHooks in Flowdock
Go to https://www.flowdock.com/oauth/applications and click the "New Application" button to create a new Developer Application account.

1. Enter a name for your account: Eg, **TeamCity**
2. Enter the following OAuth Redirect URI: **urn:ietf:wg:oauth:2.0:oob**
3. Choose a small (128x128) icon for your account. [This one is a good example](https://raw.githubusercontent.com/tcplugins/tcWebHooks/custom-templates/tcwebhooks-core/src/docs/images/TeamCity.png).
4. Scroll to the bottom and click **Save**

Your developer application account should now be created. Next, let's create a new Source

### Creating a new Source for tcWebHooks in Flowdock
If you have followed the instructions above, you will have an application called "TeamCity".

1. On the developer application page click the button named **Tools** (or scroll down).
2. Fill in the form to create a new Source.
3. Give your source a name, something like **tcWebHooks** would be fine.
4. Choose a Flow to post into. You probably have one called **Main**, or you can choose another if you would prefer.
5. Click the **Generate Source** button.
6. Copy the generated Flow token. You need to use this for the URL when configuring tcWebHooks.

### Install Flowdock template
Until Flowdock template is baked into a standard (Java) template (planned for [version 1.1 final](https://github.com/tcplugins/tcWebHooks/milestones/v1.1)), it needs to be added as an XML declared template.

1. Download the [Flowdock template](https://github.com/tcplugins/tcWebHooks/blob/custom-templates/tcwebhooks-core/src/test/resources/webhook-templates-flowdock-example.xml).
2. Install the file into **.BuildServer/config/**  This is possible from the TeamCity UI by going to *teamcity_server*/admin/admin.html?item=diagnostics&tab=dataDir and uploading the file.
When uploading a file in the UI, add **/config** to the end of the path, and set the file name as **webhook-templates.xml**
3. The template should be loaded. You should see logs similar to the following in teamcity-server.log

```
INFO - ntrollers.FileBrowseController - File uploaded: /opt/TeamCity/BuildServer/config/webhook-templates.xml by 'netwolfuk' {id=1} 
INFO -   jetbrains.buildServer.SERVER - WebHookTemplateFileChangeHandler ::Handling change to file: /opt/TeamCity/BuildServer/config/webhook-templates.xml requested by FileWatcher 
INFO -   jetbrains.buildServer.SERVER - WebHookTemplateManager :: un-registering all XML config templates. 
INFO -   jetbrains.buildServer.SERVER - WebHookTemplateManager :: Registering XML template flowdock with rank of 30 
INFO -   jetbrains.buildServer.SERVER - WebHookTemplateManager :: Templates list is 4 items long. Templates are ranked in the following order.. 
INFO -   jetbrains.buildServer.SERVER - WebHookTemplateManager :: Template Name: elasticsearch Rank: 14 
INFO -   jetbrains.buildServer.SERVER - WebHookTemplateManager :: Template Name: slack.com Rank: 15 
INFO -   jetbrains.buildServer.SERVER - WebHookTemplateManager :: Template Name: flowdock Rank: 30 
INFO -   jetbrains.buildServer.SERVER - WebHookTemplateManager :: Template Name: none Rank: 500
```

### Add a new WebHook to TeamCity.

If you have not already installed the tcWebHooks plugin in TeamCity, see the [[installing|Installing]] documentation.

1. Navigate to the WebHooks tab in any project or build in TeamCity. 
2. Click the applicable **Edit Project webhooks** link.
3. Create a new WebHook.
4. Enter the URL as https://api.flowdock.com/messages?flow_token=*your_flow_token*  Use the flow token value obtained in step 6 above.
5. Choose **Flowdock Integration** as the Payload Format.
6. Select the Build Events you'd like to be posted into your flow.
7. Click **Save**.


