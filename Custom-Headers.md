_Since 1.1 Alpha16_

It's possible to add custom headers to a webhook request by adding a `<headers>` element to the `plugin-settings.xml` file. 

An example configuration:

      <headers>
        <header name="my-header-showing-build-name" value="${buildName}" />
      </headers>


Note: if you simple want to add a Basic Auth or Bearer auth header, it is easier to just configure [Authentication](Enabling-Authentication) in the UI inside the *Extra Config* tab when editing or creating a webhook.