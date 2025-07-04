This page details the process of manually migrating webhooks. Typically, this is from the v2 format (`plugin-settings.xml`) to the v3 format (ProjectFeatures).

For most users, the webhooks will be migrated automatically the first time the v3 plugin starts. However, there are scenarios when this does not work.

- Project Settings are stored in VCS as Kotlin. Allow editing project settings via UI is disabled.
- Project Settings are stored in VCS as Kotlin. Allow editing project settings via UI is enabled.
- Project Settings are stored in VCS as Kotlin. Allow editing project settings via UI is enabled. I have a diff file.
- Project Settings are stored in VCS as XML. Allow editing project settings via UI is disabled.
- Project Settings are stored in VCS as XML. Allow editing project settings via UI is enabled.
- Project Settings are not stored in VCS. Some or all webhooks have vanished.
- Project Settings are not stored in VCS. There are expected (ghost) webhooks.


