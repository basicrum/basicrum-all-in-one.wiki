According to [Symfonycasts | Symfony4 - Doctrine & the Database](https://symfonycasts.com/screencast/symfony-doctrine/database-migrations)
> The make:migration command look at the entity, look at the database, determined the difference between the two, then generate the SQL necessary to update the database.

So if bin/console make:migration creates migration file with ALTER TABLE entries in it, obviously there is some difference between real MySQL table and entity file for this table.