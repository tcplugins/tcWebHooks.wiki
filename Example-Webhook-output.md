## Legacy Webhooks
In the 0.9.x.x versions of the tcWebHooks plugin there are five payload formats included.
These formats are also available in the 1.1.x.x versions, but WebHook Templates may be more convenient (see below).

1. [JSON](Example-Webhook-Output---JSON)
1. Tailored JSON 
1. [Name Value Pairs](Example-Webhook-Output---Name-Value-Pairs)
1. [XML](Example-Webhook-Output---XML)
1. None

For most of the above formats, the output simply the conversion of the Payload object into the relevant format. This does not provide for much customisation of the payload content, and also means that all detail in the payload object is sent to the webhook endpoint. This is mainly historical, as I assumed most endpoints would be custom anyway, but it seems that most people using the tcWebHooks plugin are sending messages to third party endpoints. 

There is some customisation available for adding extra properties to the payload. For more information on adding extra properties, see [Custom Payload Parameters](Custom-Payload-Parameters).

## WebHook Templates
In the 1.1.x.x (currently in alpha) there is a new [[template concept|WebHook-Templates-:-An-Introduction]], in which the output is templated by creating a template containing a specific payload. This template can then be used by any webhook configured in TeamCity.

Example Templates include:
* Flowdock: A template for sending JSON formatted messages to the flowdock service.
* ElasticSearch: A template for POSTing events to the Elastic HTTP REST service.
* Slack (in development): For posting to a Slack channel.

A UI for building one's own templates has also being developed (_since since 1.1-alpha11.180.231_), so that one can build new templates from scratch or based on an existing template.  