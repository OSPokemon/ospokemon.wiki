# Runtime Options
The ```ospokemon``` executable acknowledges many runtime options. You can set the game server port, mail server location, database connection, account password salt, and stuff like that. For a full list, see ```settings.example.txt``` or run ```$ ospokemon -h```.

Runtime options can be declared through command line flags or using a settings file.

# OSPokemon Settings File
The settings file will be used if it is the only argument passed. As in ```$ ospokemon settings.myserver.txt```. All items are optional. Any lines beginning with ```#``` are treated as comments. 

# Command Line Options

The easiest one to understand is ```log``` as in ```$ ospokemon -log=debug```. Any options that use non-string datatypes are parsed using standard ```strconv```. 