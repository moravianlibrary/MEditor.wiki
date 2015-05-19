## Připojení do databáze
V případě problémů Meditoru, může být užitečné nahlédnout do databáze.

Provede se příkazy

`docker-compose ps` (v adresáři kde je `docker-compose.yml`)

`docker exec -it meditor_meditorPostgres_1 bash` (případně použijeme jméno kontejneru, které nám vypsal předchozí příkaz)


jsme uvnitř kontejneru, nyní už klasicky

`su postgres`

`psql meditor`