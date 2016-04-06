In the 0.9.x.x versions of the tcWebHooks plugin there are five payload formats included.
1. JSON
1. Tailored JSON 
1. Name Value Pairs
1. XML
1. None

For most of the above formats, the output simply the conversion of the Payload object into the relevant format. This does not provide for much customisation of the payload content, and also means that all detail in the payload object is sent to the webhook endpoint. This is mainly historical, as I assumed most endpoints would be custom anyway, but it seems that most people using the tcWebHooks plugin are sending messages to third party endpoints. 

There is some customisation available for adding extra properties to the payload. For more information on adding extra properties, see (Custom Message Templates)[Custom-Message-Templates]

In the 1.1.x.x (currently in alpha) there is a new template concept, in which the output is templated by template 