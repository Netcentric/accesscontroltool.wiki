### Documentation

https://github.com/Netcentric/accesscontroltool/blob/develop/README.md

### Tips & Tricks

**1.	How to delete old groups and their ACEs not used any more.**

- If there is a one-to-one mapping from old groups to new groups (e.g. if just location or naming scheme has changed), the property "migrateFrom" can be used: https://github.com/Netcentric/accesscontroltool/blob/develop/docs/Configuration.md#group-migration
- For deleting obsolete groups, https://github.com/Netcentric/accesscontroltool/blob/develop/docs/AdvancedFeatures.md#automatically-purge-obsolete-groups-and-users-since-191 can be used
