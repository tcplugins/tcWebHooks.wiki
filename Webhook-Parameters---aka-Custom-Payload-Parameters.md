Webhook Parameters are user defined values that can be inserted into the webhook payload or used as variables in templates.

They are available in legacy payloads in the`extra parameters` map, or can be referenced in templates using the appropriate variable reference notation for that template type. Eg, `${variableName}` in the standard template engine.

There are a number of different ways to define Webhook Parameters.

1. Create a Webhook Project Parameter on the webhook edit screen.
2. Define a TeamCity Build Parameter in a project or build configuration with the `webhook.` prefix.
3. Manually edit a project `plugin-settings.xml` file and add it to a Webhook.

### Define a TeamCity Build Parameter in a project or build configuration


1. Let say, you have `your_value` variable in a TeamCity build.
2. Create a new variable to the build as [name: `webhook.your_value`, value: `%your_value%`].
3. In a tcWebHooks template, only `${your_value}` placeholder is enough to show up a value. No `webhook` is required as the tcWebHooks plugin removes `webhook.` prefix.

In lieu of more detailed docs, there are a few blog posts about adding properties to the webhook payload.

- https://netwolfuk.wordpress.com/2014/08/15/integrating-teamcity-with-slack-com-using-webhooks/
- https://netwolfuk.wordpress.com/2014/09/22/building-tcwebhooks-custom-parameters-from-teamcity-build-parameters/

