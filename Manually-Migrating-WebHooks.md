This page details the process of manually migrating webhooks. Typically, this is from the v2 format (`plugin-settings.xml`) to the v3 format (ProjectFeatures).

For most users, the webhooks will be migrated automatically the first time the v3 plugin starts. However, there are scenarios when this does not work.

- [[Project Settings are stored in VCS as Kotlin. Allow editing project settings via UI is disabled.|Manually-Migrating-WebHooks#project-settings-are-stored-in-vcs-as-kotlin-allow-editing-project-settings-via-ui-is-disabled]]
- Project Settings are stored in VCS as Kotlin. Allow editing project settings via UI is enabled.
- Project Settings are stored in VCS as Kotlin. Allow editing project settings via UI is enabled. I have a diff file.
- Project Settings are stored in VCS as XML. Allow editing project settings via UI is disabled.
- Project Settings are stored in VCS as XML. Allow editing project settings via UI is enabled.
- Project Settings are not stored in VCS. Some or all webhooks have vanished from the UI.
- Project Settings are not stored in VCS. There are unexpected (ghost) webhooks showing in the UI.

### Project Settings are stored in VCS as Kotlin. Allow editing project settings via UI is disabled.
It is not possible for tcWebHooks to migrate webhooks into VCS automatically. The `settings.kts` file must be manually updated in the kotlin DSL format. Fortunately tcWebHooks can generate the KotlinDSL for these webhooks to ease the process of generating valid. 
1. The migration report generated on first run should contain example KotlinDSL configurations for existing webhooks. They are grouped together in the file for each project.
2. Visiting `/webhooks/migration.html?project=MyProjectId` in TeamCity will display KotLin configurations for all webhooks found in `plugin-settings.xml`. Note: Replace `MyProjectId` with the project Id of the relevant TeamCity project. 