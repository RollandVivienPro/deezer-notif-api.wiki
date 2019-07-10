
`composer install
php bin/console doctrine:database:create
php bin/console doctrine:database:import "src/DataFixtures/deezer-notif-api.sql"
symfony serve
`