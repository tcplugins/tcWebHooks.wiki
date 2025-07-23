This page details the process of manually migrating webhooks. Typically, this is from the v2 format (`plugin-settings.xml`) to the v3 format (ProjectFeatures).

For most users, the webhooks will be migrated automatically the first time the v3 plugin starts. However, there are scenarios when this does not work.

- [[Project Settings are stored in VCS as Kotlin. Allow editing project settings via UI is disabled.|Manually-Migrating-WebHooks#project-settings-are-stored-in-vcs-as-kotlin-allow-editing-project-settings-via-ui-is-disabled]]
- [[Project Settings are stored in VCS as Kotlin. Allow editing project settings via UI is enabled.|Manually-Migrating-WebHooks#project-settings-are-stored-in-vcs-as-kotlin-allow-editing-project-settings-via-ui-is-enabled]]
- [[Project Settings are stored in VCS as Kotlin. Allow editing project settings via UI is enabled. I have a patch file.|Manually-Migrating-WebHooks#project-settings-are-stored-in-vcs-as-kotlin-allow-editing-project-settings-via-ui-is-enabled-i-have-a-patch-file]]
- Project Settings are stored in VCS as XML. Allow editing project settings via UI is disabled.
- Project Settings are stored in VCS as XML. Allow editing project settings via UI is enabled.
- Project Settings are not stored in VCS. Some or all webhooks have vanished from the UI.
- Project Settings are not stored in VCS. There are unexpected (ghost) webhooks showing in the UI.

### Migration Processes

#### Adding Configurations to `settings.kts`

#### Removing old webhooks from `plugin-settings.xml`
Within the repository, there will be `plugin-settings.xml` files for each project. There may be sub-projects within the same repository.
Each webhook found in each of these files will need to be migrated to the `settings.kts`.

![image](https://github.com/user-attachments/assets/7ee13c7f-f9d1-46fc-a53b-6660b35e1388)

Once migrated, the `<webhooks>` element can be removed from these files. If there is no other plugin configurations in these `plugin-settings.xml` file, they can be completely removed.

### Migration Scenarios

#### Project Settings are stored in VCS as Kotlin. Allow editing project settings via UI is disabled.
It is not possible for tcWebHooks to migrate webhooks into VCS automatically. The `settings.kts` file must be manually updated in the kotlin DSL format. Fortunately tcWebHooks can generate the KotlinDSL for these webhooks to ease the process of generating valid Kotlin configurations. 
1. The migration report generated on first run should contain example KotlinDSL configurations for existing webhooks. They are grouped together in the file for each project.
2. Visiting `/webhooks/migration.html?project=MyProjectId` in TeamCity will display KotLin configurations for all webhooks found in `plugin-settings.xml`. Note: Replace `MyProjectId` with the project Id of the relevant TeamCity project.

The follow the directions on: 
- [[Adding Configurations to settings.kts|Manually-Migrating-WebHooks#adding-configurations-to-settingskts]]
- [[Removing old webhooks from plugin-settings.xml|Manually-Migrating-WebHooks#removing-old-webhooks-from-plugin-settingsxml]]

#### Project Settings are stored in VCS as Kotlin. Allow editing project settings via UI is enabled.
Although it is possible to migrate settings, the changes are created as "patch" files in the repository as a set of Name/Value pairs in a strange kotlin object.

The `settings.kts` file must then be manually updated in the kotlin DSL format based on the input from the diff files. This is not very user friendly, and it's better to just generate the webhook configuration in Kotlin from the plugin settings. For this reason migrations are not attempted automatically for KotlinDSL projects.

Fortunately tcWebHooks can generate the KotlinDSL for these webhooks to ease the process of generating valid Kotlin configurations. 
1. The migration report generated on first run should contain example KotlinDSL configurations for existing webhooks. They are grouped together in the file for each project.
2. Visiting `/webhooks/migration.html?project=MyProjectId` in TeamCity will display KotLin configurations for all webhooks found in `plugin-settings.xml`. Note: Replace `MyProjectId` with the project Id of the relevant TeamCity project.

The follow the directions on: 
- [[Adding Configurations to settings.kts|Manually-Migrating-WebHooks#adding-configurations-to-settingskts]]
- [[Removing old webhooks from plugin-settings.xml|Manually-Migrating-WebHooks#removing-old-webhooks-from-plugin-settingsxml]]

#### Project Settings are stored in VCS as Kotlin. Allow editing project settings via UI is enabled. I have a patch file.
This means that webhook changes have been made in the UI and TeamCity has peristed those changes into a patch file because it doesn't know how to convert Project Features into the tcWebHooks KotlinDSL. This is a known shortcoming of the KotlinDSL format.

Patch files are located inside a folder named `patches`. eg `.teamcity/patches/projects/_Self.kts`.
A simple patch file looks like this:
```
package patches.projects

import jetbrains.buildServer.configs.kotlin.*
import jetbrains.buildServer.configs.kotlin.Project
import jetbrains.buildServer.configs.kotlin.ui.*

/*
This patch script was generated by TeamCity on settings change in UI.
To apply the patch, change the root project
accordingly, and delete the patch script.
*/
changeProject(DslContext.projectId) {
    features {
        remove {
            feature {
                type = "tcWebHooks"
                id = "PROJECT_EXT_5"
                param("authentication", "bearer")
                param("bearerPreemptive", "true")
                param("bearerToken", "dkfjsdlfjldfjk")
                param("buildAddedToQueue", "enabled")
                param("buildRemovedFromQueue", "enabled")
                param("buildTypes", "allProjectBuilds")
                param("subProjectBuilds", "true")
                param("template", "legacy-json")
                param("url", "http://localhost:8111/webhooks/endpoint.html?vcs_test=5")
                param("webHookId", "SmallKotlinProject_WebHook_05")
            }
        }
        add {
            feature {
                type = "tcWebHooks"
                id = "PROJECT_EXT_15"
                param("buildSuccessful", "enabled")
                param("subProjectBuilds", "true")
                param("template", "microsoft-teams-2")
                param("buildFailed", "enabled")
                param("webHookId", "id_836712707")
                param("buildTypes", "allProjectBuilds")
                param("enabled", "true")
                param("url", "http://localhost:8111/webhooks/endpoint.html?vcs_test=11")
            }
        }
    }
}
```
Looking at the above patch file, we have two changes to apply.
1. Delete the webhook with a `webHookId` of `SmallKotlinProject_WebHook_05`
2. Add a new webhook with `url` of `http://localhost:8111/webhooks/endpoint.html?vcs_test=11`

To delete a webhook, find the `webHookConfiguration` in `settings.kts` with the correct `webHookId` and remove the whole block.
To add a webhook, the simplest way is to edit the webhook in the UI and copy the `Code` into `settings.kts`. We can see the Kotlin code after clicking `View as Code`. 
<img width="1106" height="1114" alt="image" src="https://github.com/user-attachments/assets/a920eab3-6be4-49d2-9f80-63bedb582de4" />

