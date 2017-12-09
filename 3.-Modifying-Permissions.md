## Modifying Permissions

You can edit permissions using ACE, see the "adding admins" section, this also supports groups with specific permissions, as an example:

```
add_ace group.moderator command allow 					# allow all commands for moderators
add_ace group.moderator command.ban deny				# disallow banning tho
add_ace group.moderator command.unban deny			# also disallow unbanning
add_ace group.moderator command.spectate deny			# disallow spectating

```

Possible permissions are:

```
command.ban
command.kick
command.spectate
command.unban
command.teleport
```
