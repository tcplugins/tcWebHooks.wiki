Not all features are editable in the UI yet but can be configured by editing the `webhooks` element within a project's `plugin-settings.xml` file.

The `plugin-settings.xml` file is located in `_BuildServer_/config/_Project_Name_/plugins/plugin-settings.xml` and contains all the plugins settings TeamCity wishes to store for a project. This file is managed by TeamCity and TeamCity will auto-reload it a few seconds after it is edited on disk. Changes made to webhooks in the UI will also be persisted to this file a few seconds after clicking save.

The following features must be hand-edited.

* authentication- This is ability of tcWebHooks to provide credentials when POSTing to a webhook endpoint. Currently only tested with Basic Auth. Digest may work as well.
* trigger-filters - Filter a webhook so that it only fires if a regular expression is matched. Supports multiple filters which all must match.
* parameters - A way to define extra parameters which get sent as part of the webhook payload. Note: It's also possible to define parameters by creating "build properties" for a build in teamcity with the prefix `webhook.`, eg: `webhook.color=red`


### Example Configuration

```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings>
  <webhooks enabled="true">
    <webhook url="http://localhost:58001/200" enabled="true" format="jsontemplate" template="elasticsearch">
      <states>
        <state type="buildStarted" enabled="true" />
        <state type="changesLoaded" enabled="true" />
        <state type="beforeBuildFinish" enabled="true" />
        <state type="buildFinished" enabled="true" />
        <state type="buildBroken" enabled="false" />
        <state type="buildInterrupted" enabled="true" />
        <state type="buildSuccessful" enabled="true" />
        <state type="buildFixed" enabled="false" />
        <state type="buildFailed" enabled="true" />
        <state type="responsibilityChanged" enabled="true" />
      </states>
      <build-types enabled-for-all="true" enabled-for-subprojects="true" />
      <parameters>
	    <param name="color" value="red" />
	    <param name="notify" value="1" />
      </parameters>
      <trigger-filters>
            <filter value="${branchDisplayName}" regex="^branch-xyz$" enabled="true"/>
            <filter value="${buildInternalTypeId}" regex="^bt\d$" enabled="true"/>
      </trigger-filters>
      <auth type="userpass" enabled="true">
       	    <auth-parameters>
                    <param name="username" value="user1" />
                    <param name="password" value="user1pass" />
                    <param name="realm" value="TestRealm" />
            </auth-parameters>
      </auth>
    </webhook>
  </webhooks>
</settings>
```