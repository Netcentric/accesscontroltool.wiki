-- DRAFT --

# General Overview

| Aspect | Behaviour when added via config | Behaviour when not present in config | Current config options for behaviour | Proposed config option |
| --- | --- | --- | --- | --- |
| Users and Groups | are created | not removed | `obsolete_authorizables` can be used [docu](https://github.com/Netcentric/accesscontroltool/blob/develop/docs/AdvancedFeatures.md#automatically-purge-obsolete-groups-and-users) | leave as is | 
| Relationships of users groups not leaving the "config space" | are created | are removed | none | none |


# Current State (as of v2.0.2)
* Relationships leaving the "config space" for both `isMemberOf` and `members` that are externally created and shall remain untouched by AC Tool can be configured via `keepExistingMembershipsForGroupNamesRegEx`: https://github.com/Netcentric/accesscontroltool/blob/develop/docs/AdvancedFeatures.md#configure-memberships-to-dynamic-groups
* ACEs for a certain group: [#212](https://github.com/Netcentric/accesscontroltool/issues/212) proposing a property `ignoreAcesInPaths` or `restrictAcesRegex`