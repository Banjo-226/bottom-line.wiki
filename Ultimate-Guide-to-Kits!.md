# Ultimate guide to kits!
## Permissions
All kits have their own permission. If the player has the permission `bottomline.kit.<name>` they can spawn the kit, but if they don't have that permission they will be denied to get the kit. If you want a player to have permission to all of the kits, give them `bottomline.kit.all`
To override the costs of a kit, simply give the player `bottomline.kit.costoverride`
To have permission to the command overall, just have the permission bottomline.kit

## Creating
There is a whole section for kits in the configuration file, as of version 1.2.
The default kits section in the configuration is this:
In the kits area, there is also an option to change the permission message if the play has no permission to the kit. See [permissions](https://github.com/Banjo-226/bottom-line/wiki/Ultimate-Guide-to-Kits!#permissions)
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

Now, to create a kit all that is required to make a kit is add an indent by two spaces below kits, or below another kit, then write the name of the kit followed by a column. We adding another kit to the default kits, to give us two kits over all.
<pre><code>kits:
  example:
    cost: 0
    items:
    - 4 10 name:&4Introducing_kits;lore:&cTo_BottomLine!
  github:</code></pre>

After that, add a new line and then add another two spaces and write cost followed by a column and an amount, like so:
<pre><code>kits:
  example:
    cost: 0
    items:
    - 4 10 name:&4Introducing_kits;lore:&cTo_BottomLine!
  github:
    cost: 100.00</code></pre>

Once you do that now we can start adding items. I will be adding 3 items. A 4 birch logs, 2 cobblestone with the name of My fave cobble! and the lore of Mined from the ground..., and a single jungle wood plank with the lore of From the jungle!
<pre><code>kits:
  example:
    cost: 0
    items:
    - 4 10 name:&4Introducing_kits;lore:&cTo_BottomLine!
  github:
    cost: 100.00
    items:
    - log 4
    - 4 2 name:&4My_fave_cobble;lore:&cMined_from_the_ground...
    - 5:3 1 lore:&bFrom_the_jungle!</code></pre>
Now you can save that, reload the config (/core rl) and do /kit github!

### Outcome of github kit
[![https://gyazo.com/b7bf9136498d06560a0160b888086a7e](https://i.gyazo.com/b7bf9136498d06560a0160b888086a7e.gif)](https://gyazo.com/b7bf9136498d06560a0160b888086a7e)

## Show kits
Simply, from console or in game, type /showkits [kit]
This is an example of showing the kit we made above, github:
[![https://gyazo.com/16a85eb082802238f1b2d665c3f2c93c](https://i.gyazo.com/16a85eb082802238f1b2d665c3f2c93c.png)](https://gyazo.com/16a85eb082802238f1b2d665c3f2c93c)

## Kit signs
As of update 1.2.1, you can now do a kit sign. The format can be done like so:
<pre><code>[kits]
your-kit-name-here</pre></code>
This can give players a kit if they have the respective permission. This is just a small addition to the kit features.