This method is deprecated because only allows you to change the contents of the buildStatusHtml.
It's much more useful to define a property of any name and use that.

By default, the payload from tcWebHooks contains an entry called "htmlBuildStatus".
This is an HTML message that contains some information about the build result and links back to the TeamCity server.

The contents of this entry can be customised by declaring a custom template inside a webhook configuration.
Currently, this cannot be edited using the UI, but that is on the roadmap.
In the mean time, here is an example configuration adding branch information into the message.
Unfortunately, it's HTML embedded inside XML, so all the HTML tags need to be escaped.

		<custom-templates>
			<custom-template type='buildStatusHtml' template='&lt;span class="tcWebHooksMessage"&gt;&lt;a href="${rootUrl}/project.html?projectId=${projectId}"&gt;${projectName}&lt;/a&gt; :: &lt;a href="${rootUrl}/viewType.html?buildTypeId=${buildTypeId}"&gt;${buildName}&lt;/a&gt; # &lt;a href="${rootUrl}/viewLog.html?buildTypeId=${buildTypeId}&amp;buildId=${buildId}"&gt;&lt;strong&gt;${buildNumber} : ${env.teamcity_build_branch}&lt;/strong&gt;&lt;/a&gt; has &lt;strong&gt;${buildStateDescription}&lt;/strong&gt; with a status of &lt;a href="${rootUrl}/viewLog.html?buildTypeId=${buildTypeId}&amp;buildId=${buildId}"&gt; &lt;strong&gt;${buildResult}&lt;/strong&gt;&lt;/a&gt; and was triggered by &lt;strong&gt;${triggeredBy}&lt;/strong&gt;&lt;/span&gt;' enabled='true' />
		</custom-templates>

It might be easier to view the code on pastebin: http://pastebin.com/QzBmgqK8

The reason the variable is called "buildStatusHtml" is because that the keyword that HipChat used way back in the day. Version 1 of the HipChat API looked for this form encoded variable in the POST request from tcWebHooks.

There are a number of blog posts about customising payload content:
* [[Custom Templates and branches in tcWebHooks|https://netwolfuk.wordpress.com/2013/08/31/custom-templates-and-branches-in-tcwebhooks/]]
* [[Integrating TeamCity with Slack.com using WebHooks|https://netwolfuk.wordpress.com/2014/08/15/integrating-teamcity-with-slack-com-using-webhooks/]]
* [[New tcWebhooks payload format : Tailored JSON|https://netwolfuk.wordpress.com/2014/09/23/new-tcwebhooks-payload-format-tailored-json/]]


Hopefully soon, this page will be redundant, and messages (and templates) will be able to be edited in the UI.