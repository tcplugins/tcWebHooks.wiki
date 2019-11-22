If you want to put custom variables as a template value, walkthrough as below.

1. Let say, you have `your_value` variable in a TeamCity build.
2. Create a new variable to the build as [name: `webhook.your_value`, value: `%your_value%`].
3. In a tcWebHooks template, only `${your_value}` placeholder is enough to show up a value. No `webhook` is required as the tcWebHooks plugin removes `webhook.` prefix.

In lieu of more detailed docs, there are a few blog posts about adding properties to the webhook payload.

- https://netwolfuk.wordpress.com/2014/08/15/integrating-teamcity-with-slack-com-using-webhooks/
- https://netwolfuk.wordpress.com/2014/09/22/building-tcwebhooks-custom-parameters-from-teamcity-build-parameters/

