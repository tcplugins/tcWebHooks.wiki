_Since tcWebHooks 3.0.0-alpha.1_

This example shows how the webhooks stored as Project Features.
- The [[Example-webhook-in-plugin‐settings.xml]] page shows the same webhook configured using the old format.
- The [[Example-settings.kts]] page shows the same webhook configured using the tcWebHooks `KotlinDSL`.

```xml
<project>
    <project-extensions>
        <extension id="PROJECT_EXT_1" type="tcWebHooks">
            <parameters>
                <param name="webHookId" value="id_65649376"/>
                <param name="url" value="http://localhost:58001/auth/200"/>
                <param name="template" value="legacy-json"/>
                <param name="enabled" value="true"/>
                <param name="buildTypes" value="selectedProjectBuilds"/>
                <param name="subProjectBuilds" value="true"/>
                <param name="buildTypeIds" value="RootProjectId_TcWebHooks,RootProjectId_TcDummyDeb"/>
                <param name="buildStarted" value="enabled"/>
                <param name="changesLoaded" value="enabled"/>
                <param name="buildInterrupted" value="enabled"/>
                <param name="beforeBuildFinish" value="enabled"/>
                <param name="buildSuccessful" value="enabled"/>
                <param name="buildFailed" value="enabled"/>
                <param name="responsibilityChanged" value="enabled"/>
                <param name="triggerFilter_0_value" value="${branchDisplayName}"/>
                <param name="triggerFilter_0_regex" value="^master$"/>
                <param name="triggerFilter_0_enabled" value="true"/>
                <param name="triggerFilter_1_value" value="${buildInternalTypeId}"/>
                <param name="triggerFilter_1_regex" value="^bt\d$"/>
                <param name="triggerFilter_1_enabled" value="true"/>
                <param name="header_0_name" value="zxc"/>
                <param name="header_0_value" value="zxczxczxcxzc"/>
                <param name="parameter_0_name" value="color"/>
                <param name="parameter_0_value" value="red"/>
                <param name="parameter_0_secure" value="false"/>
                <param name="parameter_0_includedInLegacyPayloads" value="true"/>
                <param name="parameter_0_forceResolveTeamCityVariable" value="false"/>
                <param name="parameter_0_templateEngine" value="STANDARD"/>
                <param name="parameter_1_name" value="notify"/>
                <param name="parameter_1_value" value="1"/>
                <param name="parameter_1_secure" value="false"/>
                <param name="parameter_1_includedInLegacyPayloads" value="true"/>
                <param name="parameter_1_forceResolveTeamCityVariable" value="false"/>
                <param name="parameter_1_templateEngine" value="STANDARD"/>
                <param name="parameter_2_name" value="branchName"/>
                <param name="parameter_2_value" value="${branchDisplayName}"/>
                <param name="parameter_2_secure" value="false"/>
                <param name="parameter_2_includedInLegacyPayloads" value="true"/>
                <param name="parameter_2_forceResolveTeamCityVariable" value="true"/>
                <param name="parameter_2_templateEngine" value="VELOCITY"/>
                <param name="bearerToken" value="${test.thing1}"/>
                <param name="authentication" value="bearer"/>
            </parameters>
        </extension>
    </project-extensions>
</project>
```