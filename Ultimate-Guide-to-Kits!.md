## Ultimate guide to kits!
### Permissions
All kits have their own permission. If the player has the permission `bottomline.kit.<name>` they can spawn the kit, but if they don't have that permission they will be denied to get the kit. If you want a player to have permission to all of the kits, give them `bottomline.kit.*`
To override the costs of a kit, simply give the player `bottomline.kit.costoverride`
To have permission to the command overall, just have the permission bottomline.kit

### Creating
There is a whole section for kits in the configuration file, as of version 1.2.
The default kits section in the configuration is this:
In the kits area, there is also an option to change the permission message if the play has no permission to the kit. See [permissions](http://https://github.com/Banjo-226/bottom-line/wiki/Ultimate-Guide-to-Kits!#Permissions)
<pre><code># KITS #
# The kits section can be set out exactly like /i
# An example of spawning 10 cobblestone with the name of My favourite cobble! in red, and a lore of BottomLine with a 10 dollar fee would be like this:
# kits:
#   examplekit:
#     cost: 10
#     items:
#     - 4 10 name:&4My_favourite_cobble;lore:&aBottomLine
noKitPermission: '&cInsufficient permissions to use that kit!'
kits:
  example:
    cost: 0
    items:
    - 4 10 name:&4Introducing_kits;lore:&cTo_BottomLine!</code></pre>