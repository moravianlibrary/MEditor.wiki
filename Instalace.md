**Tip:** Meditor slouží k editaci a vytváření dokumentů v úložiště Fedora Commons. Nad tímto úložištěm je možné provozovat prezentační systém Kramerius, který je možné také prozovat v Dockeru, viz [Provoz Krameria v Dockeru](https://github.com/moravianlibrary/kramerius/wiki/Provoz-Krameria-v--Dockeru)

**Poznámka:** V MEditoru je nyní distribuován s interním imageserverem IIPImage. Systémovější by bylo mít tuto komponentu přibalenou u Krameria nebo jako zvláštní server. Brzo bude vyřešeno a migrace dat bude velmi jednoduchá.

MEditor se skládá z několik komponent, které jsou baleny v kontejnerech pomocí [Dockeru](https://www.docker.com/). Tyto kontejnery jsou potom spojeny pomocí nástroje [Docker-compose](https://docs.docker.com/compose/)

**Doporučené požadavky**
- 2 jádra
- 4 GB RAM
- systémový oddíl 20 GB (EXT4)
- datový oddíl připojený na mountpoint /data - 100 GB
- jakýkoliv 64-bitový Linux na který jde nainstalovat Docker (v MZK používáme [Fedora Server](https://getfedora.org/cs/server/), ale je možné použít i Debian Wheezy nebo Ubuntu)

Poté co nainstalujeme balíky Dockeru a Docker-compose, si například v adresáři /root/meditor/ vytvoříme soubor docker-compose.yml s obsahem:

<pre>
medit:
  image: moravianlibrary/meditor
  ports:
    - "80:80"
    - "443:443"
    - "8000:8000"
  volumes:
    - /data/meditor:/meditor-data
    - /data/meditor/logs:/home/meditor/tomcat/logs
    - /mnt/sshfs/imageserver-data/:/imageserver-data
    - /etc/localtime:/etc/localtime
  command: /init.sh
  links:
    - meditorPostgres:meditorPostgres
meditorPostgres:
  image: "postgres:9.3"
  environment:
    - POSTGRES_USER=meditor
    - POSTGRES_PASSWORD=meditor
  volumes:
    - /data/meditor/postgres:/var/lib/postgresql/data
    - /etc/localtime:/etc/localtime
  ports:
    - "5432:5432"
postgresbackup:
  image: moravianlibrary/postgresbackup
  environment:
    - POSTGRES_USER=meditor
    - POSTGRES_PASSWORD=meditor
  links:
    - meditorPostgres:meditorPostgres
  volumes:
   - /data/meditor/backup:/backup
   - /etc/localtime:/etc/localtime
</pre> 

Poté v tomto adresáři spustíme příkaz fig up a MEditor je nastartován.



**Konfigurace MEditoru**
Nyní je nutné MEditor nakonfigurovat. Konfigurační souboury se nachází v adresáři `/data/meditor/.meditor`, v tomto adresáři otevřete soubor configuration.properties a změňte následující direktivy:
* fedoraHost
* fedoraLogin
* fedoraPassword
* fedoraVersion
* krameriusHost
* krameriusLogin
* krameriusPassword
* hostname - zde vložte doménové jméno meditoru
* imageServer.url - zde vložte doménový alias pro imageserver, následovaný řetězcem /imageserver/

[Popis dalších konfiguračních direktiv](https://github.com/moravianlibrary/MEditor/wiki/Configuration-Properties-File)

