For background info, see #43

> :warning: After cleaning the TeamCity REST API jar, TeamCity will be degraded until it is restarted.
It's advisable to run the clean tool and then restart TeamCity immediately after.

### Cleaning the TeamCity REST API Plugin
![](https://raw.githubusercontent.com/tcplugins/tcWebHooks/b67efe4995e93b9e69d9f5934e0b3f28324c6d11/docs/images/Screenshot_REST_API_JAXB_01.png)

![](https://raw.githubusercontent.com/tcplugins/tcWebHooks/b67efe4995e93b9e69d9f5934e0b3f28324c6d11/docs/images/Screenshot_REST_API_JAXB_02.png)

![](https://raw.githubusercontent.com/tcplugins/tcWebHooks/b67efe4995e93b9e69d9f5934e0b3f28324c6d11/docs/images/Screenshot_REST_API_JAXB_03.png)

## Manual Intervention
On Windows, in certain configurations, it is not possible to remove the jars from the `.unpacked` folder because Windows has the files open and locked. In that case, please do the following:
1. Copy the *Unpacked Location* location from the WebHook REST API Admin page.
1. Open a Windows Explorer window on the server at that location.
1. Navigate into the "server" sub folder.
1. Stop the TeamCity service using Windows Services (or however you control the TeamCity process on Windows)
1. Delete the two files jaxb jar files. The should delete OK because TeamCity no longer has them open.
1. Start the TeamCity service again using Windows Services.