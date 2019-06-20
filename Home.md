#### Permission Packs is an open-source Spigot project that does exactly what the title describes.
## Description
By installing this plugin you get access to dozens of (very useful) permission preset packs.

Permission Packs is a plugin meant to save people a lot of time on server setup. This plugin will provide the user with a wide selection of permission packs that vary from huge preset packs like the [Basic Rank Pack](https://github.com/MineGlade/PermissionPacks/wiki/Basic) to very specific Permissions like [WorldEdit Navigation](https://github.com/MineGlade/PermissionPacks/wiki/WorldEdit/#Navigation)

## Hierarchy
There is a set Hierarchy that every permission pack will follow.
Every permission pack should be categorized as follows:
* every permission node starts with `permpack.`
* every sub-node tier will contain the children for the recursive subnodes (with the exception for rank pack sub-nodes) 
* the first sub-node should always be the plugin this permission pack is meant for. (`permpack.worldedit`)
* for every plugin there should be a preset for `...basic`, `...novice`, `...premium`, `...moderator`, and `...admin`.
* level-2 sub-nodes for each plugin will be categorized for what they are used for. (`permpack.worldedit.navigation`)

## Submission Guide
1. Make sure the plugin does not already exist.
2. Fork the repository
3. Edit the [plugin.yml](https://github.com/MineGlade/PermissionPacks/blob/master/src/main/resources/plugin.yml)
4. Follow the [Hierarchy](https://github.com/MineGlade/PermissionPacks/wiki#Hierarchy) rules mentioned before.
5. Create a Pull Request.

## Pages
###### [Home](https://github.com/MineGlade/PermissionPacks/wiki)
###### [Rank Packs](https://github.com/MineGlade/PermissionPacks/wiki/Rank-Packs)
* ####### [Basic](https://github.com/MineGlade/PermissionPacks/wiki/Basic)
* ####### [Novice](https://github.com/MineGlade/PermissionPacks/wiki/Novice)
* ####### [Premium](https://github.com/MineGlade/PermissionPacks/wiki/Permium)
* ####### [Moderator](https://github.com/MineGlade/PermissionPacks/wiki/Moderator)
* ####### [Admin](https://github.com/MineGlade/PermissionPacks/wiki/Admin)
###### [Plugin Packs](https://github.com/MineGlade/PermissionPacks/wiki/Plugin-Packs)
* [WorldEdit](https://github.com/MineGlade/PermissionPacks/wiki/WorldEdit)

***
### [License](https://github.com/MineGlade/PermissionPacks/blob/master/LICENSE)