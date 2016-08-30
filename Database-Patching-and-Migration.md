# Database Patching and Migration

The ```ospokemon``` executable will verify the database version on launch. The database patch must match the hard-coded value in the source. Database versioning uses the ```schema_migration``` table.

# Patching
```$ ospokemon -dbpath=$OSPOKEMONDB -patchpath=$GOPATH/src/github.com/ospokemon/ospokemon/migrations```