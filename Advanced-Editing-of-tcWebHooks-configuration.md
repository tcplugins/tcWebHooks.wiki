Not all features are editable in the UI yet but can be configured by editing the project-settings.xml file.

The pluggin-settingsThere is a copy of this file is located 

The following features must be hand-edited.

* authentication- This is ability of tcWebHooks to provide credentials when POSTing to a webhook endpoint. Currently only tested with Basic Auth. Digest may work as well.
* trigger-filters - Filter a webhook so that it only fires if a regular expression is matched. Supports multiple filters which all must match.


Example Configuration