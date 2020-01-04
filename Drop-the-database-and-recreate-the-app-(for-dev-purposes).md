## Drop database

```
php bin/console doctrine:database:drop --force
```

## Recreate application

```
php bin/console doctrine:database:create

php bin/console doctrine:migrations:migrate

php bin/console app:fill-initial-data
```
