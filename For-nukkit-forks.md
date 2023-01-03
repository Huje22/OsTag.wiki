# For Nukkit Forks
If you are using some nukkit fork check if the fork has a new movement system,



What if it doesn't?

set ``movement-server`` to false



What if it has?

set ``movement-server`` to true



What does it give me?

if your fork has a new movement system, the plugin can record when player  using the keyboard or, for example, a game pad.


### Regular Nukkit or Nukkit PME1
if you use regular nukkit or nukkit pme1 , you don't need to set extra thread with ``movement-server``

### PowerNukkitX
If you are using powernukkitx change in server properties

``server-authoritative-movement=client-auth``

to

``server-authoritative-movement=server-auth``

or set (in plugin config)

``movement-server`` to false

### PowerNukkit
If you use PowerNukkit set

``movement-server`` to false

