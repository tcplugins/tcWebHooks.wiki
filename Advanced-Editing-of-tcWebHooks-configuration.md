Not all features are editable in the UI yet but can be configured by editing the project-settings.xml file.

The following features must be hand-edited.

* Authentication
  This is ability of tcWebHooks to provide credentials when POSTing to a webhook endpoint. Currently only tested with Basic Auth. Digest may work as well.
* F