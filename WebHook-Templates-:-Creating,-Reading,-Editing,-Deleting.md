There are four ways to create, read, edit or delete a webhook template.

From most convenient to least convenient:
1. Use the [[Web UI|WebHook Templates : Web UI]] located at `/webhooks/templates.html` 
   _since 1.1-alpha11.180.231_ (requires tcWebHooks-REST-API plugin installed).
2. Use the REST API located at `/app/rest/webhooks/templates`
   _since 1.1-alpha11.180.231_ (requires tcWebHooks-REST-API plugin installed).
3. Edit the `webhook-templates.xml` file stored in `BuildServer/config/` using the TeamCity admin GUI.
4. Edit the `webhook-templates.xml` file stored in `BuildServer/config/` using a text editor.
 
More information about the `webhook-templates.xml` file is on [[its own page|WebHook-Templates-:-webhook-templates-xml]]