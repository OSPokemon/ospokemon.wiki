You will need to build/install the program. [Click here for more information about installing golang](https://golang.org/dl/)

# Runtime options

By default, `ospokemon` will use local paths for a database connection and web pages. That is to say it looks for a SQLite database (`ospokemon.db`) in the current working directory, as well as `www` folder for it's web pages.

Runtime options are listed in `settings.example.txt` with default values. `ospokemon` will load a local `settings.txt` file if one is available. The binary may also be called using command line flags for any option defined in the settings file.