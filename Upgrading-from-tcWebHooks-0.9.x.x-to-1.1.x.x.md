The tcWebHooks 1.1 version adds many new features. Upgrading should be seamless and is well unit tested.

The following is a list of new features in 1.1
##### WebHook Templates
The webhook formats in 0.9 [contain a lot of data](Example-Webhook-output), most of which is probably not necessary to be sent to your webhook endpoint. Templates allow the creation of specific payloads, which can then be reused across multiple webhooks.

There are also some templates bundled with the 1.1 release. The old webhook 0.9 payload formats are still available and are labelled as **Legacy WebHook** formats. Any webhooks configured in 0.9 will be automatically converted to use the equivalent legacy format.



##### Embedded test endpoint
Create a webhook and point it at `http://your-teamcity-server/webhooks/endpoint.html`
This shows you the headers and body sent by your webhook.
