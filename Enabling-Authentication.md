tcWebhooks support two forms of Authentication.
1. Username/Password Authentication (Basic Auth) _Since 0.9.80.83 and 1.1-alpha5.81.121_
2. Bearer Token Authentication (Bearer) _Since 1.1-alpha16_

This page explains the options on the **Authentication** section on the **Extra Config** tab (shown below for Basic Authentication).

![Screenshot : Authentication](https://raw.githubusercontent.com/tcplugins/tcWebHooks/master/docs/images/Screenshot_AddWebHook_06_Authentication.png)

## **Username/Password Authentication (Basic Auth)** 
When _Username/Password Authentication (Basic Auth)_ is selected as the authentication Type, the following options are shown:

### **Preemptive** 
The webhook will send credentials on the first request (pre-emptively) rather than waiting for a _401 Authentication Required_ response from the server (which would include the Realm to authenticate against). 

When preemptive is disabled, each WebHook request makes two requests. The first without the _Authorization_ header, which prompts the server to return 401. The HttpClient then checks that the realm returned in the response matches. If it does then a second request is sent with the _Authorization_ header populated.

When preemptive is enabled, the Realm field is ignored and the _Authorization_ header is sent with the first (and only) request. This could be considered a small security risk, in that the client is sending the username and password before being requested to, but it saves having to do two requests for every webhook.

### **Username**
The username to present. It is combined with the password then Base64 encoded and sent as the value in the _Authorization_ header.

### **Password** 
The password to present. It is combined with the username then Base64 encoded and sent as the value in the _Authorization_ header. Be aware that the password is stored in plugin-settings.xml on the server in clear text. See [issue #53](https://github.com/tcplugins/tcWebHooks/issues/53).

### **Realm** 
The authentication realm you are expecting the endpoint point to challenge with. This setting is only effective if Preemptive is disabled. If Preemptive is disabled, then the webhook will send the request without the _Authorization_ header. If a 401 is returned requesting Basic Authenication with a Realm that matches this value, then the request is sent again with the _Authorization_ header populated.

### **Please Note** 
Base64 is not considered at all secure and is akin to sending username and password as clear text. It is designed to be easily decoded. Basic Authentication should only be used  over HTTPS.

To read more about Basic Authentication, please see the [wikipedia article](https://en.wikipedia.org/wiki/Basic_access_authentication).

## **Bearer Token Authentication (Bearer)**
When _Bearer Token Authentication (Bearer)_ is selected as the authentication Type, the following options are shown:

### **Preemptive** 
The webhook will send credentials on the first request (pre-emptively) rather than waiting for a _401 Authentication Required_ response from the server. 

When preemptive is disabled, each WebHook request makes two requests. The first without the _Authorization_ header, which prompts the server to return 401. The HttpClient then checks that host, port and http protocol (http or https) in the response matches. If it does then a second request is sent with the _Authorization_ header populated.

When preemptive is enabled, the _Authorization_ header is sent with the first (and only) request. This could be considered a small security risk, in that the client is sending the token before being requested to, but it saves having to do two requests for every webhook. In some cases it's also a requirement. See note below.

### **Please Note** 
Preemptive must be enabled for Bearer authentication to work with Atlassion Stride. This is because the 401 response from Stride does not include the `WWW-Authenticate: Bearer` header, which tells HttpClient to use the Bearer authentication scheme to resolve the credentials.

### **Bearer Token**
The token to present to the server. It is sent as the value in the _Authorization_ header. eg `Authorization: Bearer my_token`
