### Porting to 4.20

## The UI

4.20 Introduced a Facelifted and improved UI based on [Frazzle's NativeUILua](https://github.com/FrazzIe/NativeUILua), this means that EasyAdmin now **requires** [NativeUILua](https://github.com/FrazzIe/NativeUILua) to be installed on your server and to be named "NativeUI".

## Permissions

Furthermore, i added a new permission which gives Administrators the Ability to extensively modify the Server, this permission is called `easyadmin.manageserver` and should only be given to the most trustworthy people.

## The Banlist
The Banlist has now been converted to a new format using json instead of a text file like previously, this is to allow new values to be added without having to rewrite the format.

## Notes

Before updating EasyAdmin, please take a look at the [updated Modifying Permissions Page](https://github.com/Bluethefurry/EasyAdmin/wiki/3.-Modifying-Permissions) to see how to better set up the new permissions to prevent issues in the Future.