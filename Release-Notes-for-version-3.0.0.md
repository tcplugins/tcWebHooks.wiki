
## ProjectFeatures migration

Originally, TeamCity supported the configuration of plugins using a `plugin-settings.xml` file for each project. This was an XML file for which the plugin developer had full control over the schema of their plugin's configuration.

Over time, TeamCity started recommending [ProjectFeatures](https://plugins.jetbrains.com/docs/teamcity/storing-plugin-state-and-settings.html#Project-level+Settings) and moving away from `plugin-settings.xml`. However, this format only supports reading and writing to a list of Key/Value pairs. I felt this was a major limitation.

The time has come to migrate to using ProjectFeatures. There are two main reasons:
- Support for webhooks configuration via KotlinDSL.
- Work around a long standing bug where TeamCity does not reliably load `plugin-settings.xml`.
  This one causes clustered TeamCity instances to forget all the WebHooks when a node fails over.


### Goodbye `plugin-settings.xml` File
The webhooks node in the `plugin-settings.xml` file looked like this:

```xml
<webhooks enabled="true">
	<webhook url="http://localhost:58001/auth/200" enabled="true"
		template="legacy-json">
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
		<parameters>
			<param name="color" value="red" />
			<param name="notify" value="1" />
			<param name="branchName" value="${branchDisplayName}"
				secure="false" included-in-legacy-payloads="true"
				force-resolve-teamcity-variable="true" template-engine="VELOCITY" />
		</parameters>
		<auth type="bearer" enabled="true" preemptive="true">
			<auth-parameters>
				<param name="bearer" value="${test.thing1}" />
			</auth-parameters>
		</auth>
		<headers>
			<header name="zxc" value="zxczxczxcxzc" />
		</headers>
		<trigger-filters>
			<filter value="${branchDisplayName}" regex="^master$"
				enabled="true" />
			<filter value="${buildInternalTypeId}" regex="^bt\d$"
				enabled="true" />
		</trigger-filters>
		<build-types enabled-for-all="false"
			enabled-for-subprojects="true">
			<build-type id="bt1" />
			<build-type id="bt2" />
		</build-types>
	</webhook>
</webhooks>
```