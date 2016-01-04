Build provedeme příkazem ```mvn clean install``` Build funguje pro jen pro JAVA 1.7, pro verzi 1.8 nefunguje. Další informace jsou popsány komentáři v souboru [pom.xml](https://github.com/moravianlibrary/MEditor/blob/master/pom.xml)

**Tip:** Meditor slouží k editaci a vytváření dokumentů v úložiště Fedora Commons. Nad tímto úložištěm je možné provozovat prezentační systém Kramerius, který je možné také prozovat v Dockeru, viz [Provoz Krameria v Dockeru](https://github.com/moravianlibrary/kramerius-docker)


MEditor se skládá z několik komponent, které jsou baleny v kontejnerech pomocí [Dockeru](https://www.docker.com/). Tyto kontejnery jsou potom spojeny pomocí nástroje [Docker-compose](https://docs.docker.com/compose/)

**Doporučené požadavky**
- 2 jádra
- 4 GB RAM
- systémový oddíl 20 GB (EXT4)
- datový oddíl připojený na mountpoint /data - 100 GB
- jakýkoliv 64-bitový Linux na který jde nainstalovat Docker

Poté co nainstalujeme balíky Dockeru a Docker-compose, si například v adresáři /root/meditor/ vytvoříme soubor docker-compose.yml s obsahem:

<pre>
meditor:
  image: moravianlibrary/meditor
  restart: always
  environment:
   - dbName=meditor
   - dbHost=meditorPostgres
   - dbPassword=meditor
   - z39.50Profile=mzk
   - oaiUrls=https://aleph.mzk.cz/OAI
   - fedoraHost=http://fedora.mzk.cz/fedora
   - fedoraLogin=fedoraAdmin
   - fedoraPassword=*
   - fedoraVersion=3.5
   - krameriusHost=http://kramerius.mzk.cz/search
   - krameriusLogin=*
   - krameriusPassword=*
   - createIngestInfoXmlFile=no
   - documentTypes=monograph, periodical
   - imageServer.url=*
   - imageServer.known=/data/imageserver
   - imageServer.unknown=/data/imageserver/meditor/
   - imageExtension=jpg, JPG, png, tiff, tif, jpeg, jp2, pdf, wav, mp3, ogg
   - hostname=*
   - genImagesLifetime=7
   - identities=ldap
   - inputQueue=/data/meditor/import
  volumes:
    - /data/meditor:/data/meditor
    - /data/imageserver:/data/imageserver
    - /data/meditor/.meditor:/root/.meditor/
  ports:
    - "80:8080"
    - "443:8443"
  links:
    - meditorPostgres:meditorPostgres
meditorPostgres:
  image: "postgres:9.3"
  restart: always
  environment:
    - POSTGRES_USER=meditor
    - POSTGRES_PASSWORD=meditor
    - POSTGRES_DB=meditor
  volumes:
    - /data/meditor/postgres:/var/lib/postgresql/data
  ports:
    - "5432:5432"
ldap:
  image: nickstenning/slapd
  environment:
    -  LDAP_DOMAIN=medit.mzk.cz
    -  LDAP_ORGANISATION="MZK"
    -  LDAP_ROOTPASS=s3cr3tpassw0rd
  volumes:
    - /meditor-data/ldap/etc:/etc/ldap/slapd.d
    - /meditor-data/ldap/ldap:/var/lib/ldap/
phpldapadmin:
  image: windfisch/phpldapadmin
  links:
    - ldap:ldap
  environment:
    -  LDAP_HOST=ldap
    -  LDAP_BASE_DN=dc=medit,dc=mzk,dc=cz
    -  LDAP_LOGIN_DN=cn=admin,dc=medit,dc=mzk,dc=cz
  ports:
    - "444:443"
</pre> 

Je nutné změnit, některé konfigurační direktivy, dle vaší instalace, především:

* fedoraHost
* fedoraLogin
* fedoraPassword
* fedoraVersion
* krameriusHost
* krameriusLogin
* krameriusPassword
* hostname - zde vložte doménové jméno meditoru
* imageServer.url - zde vložte doménový alias pro imageserver

Poté v tomto adresáři spustíme příkaz docker-compose up -d a MEditor je nastartován.

[Popis dalších konfiguračních direktiv](https://github.com/moravianlibrary/MEditor/wiki/Configuration-Properties-File)

