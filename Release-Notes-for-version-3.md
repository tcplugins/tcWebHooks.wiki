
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
### Hello `project-config.xml`
Since tcWebHooks 3.0.0, webhook configurations are now stored in the project's `project-config.xml` as per the following example.
This is a technical detail about where the configuration is stored. If we just use TeamCity and manage all our settings from the UI, we can simply continue to configuring webhooks the same as before, and our existing webhooks should be migrated to the new format.

```xml
<project>
    <project-extensions>
        <extension id="id_532199049" type="tcWebHook">
            <parameters>
                <parameter name="webHookId" value="id_532199049"/>
                <parameter name="url" value="http://localhost:58001/auth/200"/>
                <parameter name="template" value="legacy-json"/>
                <parameter name="enabled" value="true"/>
                <parameter name="buildTypes" value="selectedProjectBuilds"/>
                <parameter name="subProjectBuilds" value="true"/>
                <parameter name="buildTypeIds" value="RootProjectId_TcWebHooks,RootProjectId_TcDummyDeb"/>
                <parameter name="buildStarted" value="enabled"/>
                <parameter name="changesLoaded" value="enabled"/>
                <parameter name="buildInterrupted" value="enabled"/>
                <parameter name="beforeBuildFinish" value="enabled"/>
                <parameter name="buildSuccessful" value="enabled"/>
                <parameter name="buildFailed" value="enabled"/>
                <parameter name="responsibilityChanged" value="enabled"/>
                <parameter name="triggerFilter_0_value" value="${branchDisplayName}"/>
                <parameter name="triggerFilter_0_regex" value="^master$"/>
                <parameter name="triggerFilter_0_enabled" value="true"/>
                <parameter name="triggerFilter_1_value" value="${buildInternalTypeId}"/>
                <parameter name="triggerFilter_1_regex" value="^bt\d$"/>
                <parameter name="triggerFilter_1_enabled" value="true"/>
                <parameter name="header_0_name" value="zxc"/>
                <parameter name="header_0_value" value="zxczxczxcxzc"/>
                <parameter name="parameter_0_name" value="color"/>
                <parameter name="parameter_0_value" value="red"/>
                <parameter name="parameter_0_secure" value="false"/>
                <parameter name="parameter_0_includedInLegacyPayloads" value="true"/>
                <parameter name="parameter_0_forceResolveTeamCityVariable" value="false"/>
                <parameter name="parameter_0_templateEngine" value="STANDARD"/>
                <parameter name="parameter_1_name" value="notify"/>
                <parameter name="parameter_1_value" value="1"/>
                <parameter name="parameter_1_secure" value="false"/>
                <parameter name="parameter_1_includedInLegacyPayloads" value="true"/>
                <parameter name="parameter_1_forceResolveTeamCityVariable" value="false"/>
                <parameter name="parameter_1_templateEngine" value="STANDARD"/>
                <parameter name="parameter_2_name" value="branchName"/>
                <parameter name="parameter_2_value" value="${branchDisplayName}"/>
                <parameter name="parameter_2_secure" value="false"/>
                <parameter name="parameter_2_includedInLegacyPayloads" value="true"/>
                <parameter name="parameter_2_forceResolveTeamCityVariable" value="true"/>
                <parameter name="parameter_2_templateEngine" value="VELOCITY"/>
                <parameter name="bearerToken" value="${test.thing1}"/>
                <parameter name="authentication" value="bearer"/>
            </parameters>
        </extension>
    </project-extensions>
</project>
```

### Managing WebHooks using the KotlinDSL
If we're using a KotlinDSL to define our TeamCity project config, we can use the following in `settings.kts`.
```kotlin
project {
    features {
        webHookConfiguration {
            webHookId = "id_572883493"
            template = "legacy-json"
            url = "http://localhost:58001/auth/200"
            buildTypes = selectedProjectBuilds {
                subProjectBuilds = true
                /* Define the specific buildTypes that this webhook should execute for.
                 * There are 3 ways to define a buildType.
                 *
                 *     This function takes an object of type "jetbrains. buildServer. configs. kotlin.BuildType".
                 *     Typically, the buildType will already be defined in this file, and we can just reference it.
                 * buildType(myBuildType)
                 *
                 *     This function takes the id of the BuildType. Again, we already know the buildType config, so
                 *     we can use that by calling toString() on it.
                 * buildTypeId(myBuildType.id.toString())
                 *
                 *     This example calls the same function, but we are hard coding the BuildType's ID string.
                 *     This is the least preferred method as it would need to be updated if the ID changes.
                 * buildTypeId("MyProjectId_MyBuildTypeId")
                 */
                
                buildTypeId{"RootProjectId_TcWebHooks"}
                buildTypeId{"RootProjectId_TcDummyDeb"}
            }
            buildStates {
                buildStarted = true
                changesLoaded = true
                buildInterrupted = true
                beforeBuildFinish = true
                buildSuccessful = true
                buildFailed = true
                responsibilityChanged = true
            }
            authentication = bearer {
                token = "${test.thing1}"
                preemptive = true
            }
            headers {
                header("zxc", "zxczxczxcxzc")
            }
            parameters {
                parameter(
                    name = "color",
                    value = "red",
                    secure = false,
                    forceResolveTeamCityVariable = false,
                    includedInLegacyPayloads = true,
                    templateEngine = "STANDARD"
                )
                parameter(
                    name = "notify",
                    value = "1",
                    secure = false,
                    forceResolveTeamCityVariable = false,
                    includedInLegacyPayloads = true,
                    templateEngine = "STANDARD"
                )
                parameter(
                    name = "branchName",
                    value = "${branchDisplayName}",
                    secure = false,
                    forceResolveTeamCityVariable = true,
                    includedInLegacyPayloads = true,
                    templateEngine = "VELOCITY"
                )
            }
        }
    }
}
```

### Conversion to using Project Features
For most users, our webhooks should be automatically converted from `plugin-settings.xml` to `project-config.xml`. This process happens the first time the version 3 plugin starts up.

The migration tool does the following:
1. Assembles list of projects
2. Checks for existing webhook file in each project's plugins settings directory. 
3. Read file and check if webhooks are found. 
4. If webhooks enabled, and webhooks count > 0 
5. Backup file with name like `plugin-settings-tcWebHooks-backup-yyyy-MM-dd_HH-mm-ss.xml` from LocalTime. 
   Do the following for each project with webhooks. 
   - Load old configs. 
   - Iterate over each webhook 
      - call addNewWebHook  
      - remove from WebHookPluginSettings internal map. 
   - Call persist on each project. This will remove the webhook from the previous settings file.
6. Add a setting to config/internal.properties for `teamcity.plugin.tcWebHooks.pluginSettingsToProjectFeaturesMigation=completed`