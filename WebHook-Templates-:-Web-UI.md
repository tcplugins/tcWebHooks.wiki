*since 1.1-alpha11.180.231*

The WebUI for editing WebHook Templates is located at: *teamcity*`/webhooks/templates.html`

<div class="alert tip">

<p><strong>Tip:</strong> To preserve your formatting within a list, make sure to indent non-fenced code blocks by eight spaces.</p>

</div>

**NOTE: Using the WebUI requires that the [tcWebHooks-REST-API plugin](https://github.com/tcplugins/tcWebHooks/releases) is also installed**

#### List of WebHook Templates
![WebHook Templates Listing](https://raw.githubusercontent.com/tcplugins/tcWebHooks/master/docs/images/Screenshot_Templates_ListTemplates.png)

#### Editing a Template
![Screenshot of Viewing a Template](https://github.com/tcplugins/tcWebHooks/blob/master/docs/images/Screenshot_Templates_ViewTemplate.png?raw=true)

#### Editing Build Event Templates
The most common task in the Edit Template Screen is to edit the content of a Build Event Template.
![Screenshot : Editing a Build Event Template](https://github.com/tcplugins/tcWebHooks/blob/master/docs/images/Screenshot_Templates_EditBuildEventTemplate.png?raw=true)
The following details are editable in this screen:
###### Build Events
Determines which build events this template payload is relevant for.
Any build events which are allocated to another build event template will be non-selectable.
###### Non-Branch and Branch Template
This is the actual content which will be POST'd by the WebHook.
Branch Template content is used by builds which have [Feature Branch support](https://confluence.jetbrains.com/display/TCD10/Working+with+Feature+Branches) enabled. Non-Branch Template content is used by all other builds.

If both Branch and Non-Branch content are the same, it's possible to use the Non-Branch template for all builds by checking the "Use Non-branch template text for Branch template text" checkbox.

###### Available Variables
The right panel displays a list of the standard webhook variables for use in the template content. Clicking an item will insert it into the template content at the current cursor location. 

###### Template Content Editor
The actual editing of the webhook payload is done via the embedded editor (actually the [Ace Editor](https://ace.c9.io/)) which has a JSON syntax checker installed.

The ace editor has some useful features like auto-completing of webhook variables, and JSON syntax validation which helps to spot things like missing commas.

#### Template Actions Menu
![Screenshot : View Template Actions Menu](https://github.com/tcplugins/tcWebHooks/blob/master/docs/images/Screenshot_Templates_TemplateMenu.png?raw=true)

#### Copy Template
![Screenshot : Copy Template](https://github.com/tcplugins/tcWebHooks/blob/master/docs/images/Screenshot_Templates_CopyTemplate.png?raw=true)