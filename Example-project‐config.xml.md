_Since tcWebHooks 3.0.0-alpha.1_

This example shows how the webhooks stored as Project Features.
- The [[Example-webhook-in-plugin‐settings.xml]] page shows the same webhook configured using the old format.
- The [[Example-settings.kts]] page shows the same webhook configured using the tcWebHooks `KotlinDSL`.

```xml
<project>
    <project-extensions>
        <extension id="id_65649376" type="tcWebHook">
            <parameters>
                <parameter name="webHookId" value="id_65649376"/>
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