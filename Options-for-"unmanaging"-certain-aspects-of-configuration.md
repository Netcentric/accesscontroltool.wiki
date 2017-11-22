-- DRAFT --

# General Overview

|Aspect|||
||||


# Current State (as of v2.0.2)
* Relationships leaving the "config space" for both `isMemberOf` and `members` that are externally created and shall remain untouched by AC Tool can be configured via `keepExistingMembershipsForGroupNamesRegEx`: https://github.com/Netcentric/accesscontroltool/blob/develop/docs/AdvancedFeatures.md#configure-memberships-to-dynamic-groups
* ACEs for a certain group: [#212](https://github.com/Netcentric/accesscontroltool/issues/212) proposing a property `ignoreAcesInPaths` or `restrictAcesRegex`