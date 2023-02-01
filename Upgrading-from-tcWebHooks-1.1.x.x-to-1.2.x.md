
###  Support for number of new build events has been added.
  - _Build Added to Queue_
  - _Build Removed from Queue by User_. All builds are removed from the queue either by a user, or by TeamCity when they start running. This listens specifically for when a user removes them from the queue.
  - _Service Message Received_. The build emits a service message in the format `##teamcity[sendWebhook]`.  It's also possible to define variables for use in a webhook by emitting a service message like `##teamcity[sendWebhook foo='bar',baz='fred']`
  - _Build Pinned_
  - _Build Unpinned_
  
  The full list of build events now supported is:

    ![image](https://user-images.githubusercontent.com/88687/215606837-1688b6e9-e07c-4abf-8ecb-859d10938d5f.png)

### Project Templates and WebHook Parameters
- A new type of template and webhook variable can be created called a `Webhook Parameter`. See the [Webhook-Parameters](Webhook-Parameters) for more information
- Templates are associated with a project. All existing and bundled templates will be available in `_Root`, but it's also possible to create a template in a sub-project if the user has `EDIT_PROJECT` permission on that sub-project. Templates are inherited by all child projects.

### Template language improvements and Velocity Support
- Templates can be in the Standard format (same as 1.1.x.x) or the new [Velocity Templating Language](https://velocity.apache.org/engine/2.3/vtl-reference.html) format. For more information regarding using Velocity in tcWebHooks, please see [[WebHook-Templates-:-The-Velocity-Templating-Engine]].
- Templates can be created as one of six payload formats. JSON, Name Value Pairs, or XML, and can use either the Standard or Velocity template engine.
  - JSON - `application/json`
  - NV Pairs - `application/x-www-form-urlencoded`. This is the format that web forms are POST'd in. 
  - XML - `text/xml`
  
### Improved UI for displaying WebHooks, Templates and Parameters
  - When editing a Project in TeamCity, the tab was renamed from "WebHooks" to "WebHooks & Templates" because it now lists Webhook configurations, project templates and project WebHook parameters.
  - Shows a count of WebHooks, Templates and Parameters inherited from higher level projects.
  - Shows details of WebHooks, Templates and Parameters in the current project.
  ![image](https://user-images.githubusercontent.com/88687/215998387-fcdb1b5d-cff0-4b5b-9617-b2a589f62287.png)

 
### Headers, Filters and Parameters editable in the UI

  ![image](https://user-images.githubusercontent.com/88687/215998777-8410339a-acf6-4554-8281-0159296ce6d9.png)

### Auto-Generated tags (classification)
- Auto-generation of tags for webhooks. Clicking a tag will search for all the webhook configurations that have the same tag.
  Note: webhooks not permissioned to see are hidden.

### Improved WebHooks administration UI with graph
- Graph of executions grouped by response code 
- An analysis of Statistics is persisted across restarts.
- Support for sharing WebHooks analytics with tcWebHooks developers (defaults to off).

  ![image](https://user-images.githubusercontent.com/88687/216000774-a5014c3f-5dc5-4a56-bb6e-080dd0cfc294.png)
