## GWT development plugin pro Firefox 26
[GWT development plugin](http://www.gwtproject.org/missing-plugin/) nefunguje na Linuxu pro Chrome. Ve Firefoxu funguje jen pro starší verze.

![](http://i.imgur.com/FY6aYfy.png)

Pro Linux si stáhneme 64 bitový [Firefox 26](https://ftp.mozilla.org/pub/mozilla.org/firefox/releases/26.0b8/linux-x86_64/en-US/), rozbalíme jej do domovského adresáře. Spustíme Firefox:

    $ cd ~/firefox
    $ ./firefox

Zakážeme aktualizace `Edit->Prefences->Advanced->Never check for updates`.

Potom přejdeme na adresu [GWT pluginu](http://www.gwtproject.org/missing-plugin/) a naistalujeme jej.

## Stažení projektu a nastavení konfiguračních souborů
Stáhneme si zdrojové kódy z Gitu:

    $ git clone https://github.com/moravianlibrary/MEditor.git

V domácím adresáři vytvoříme složku .meditor, kam nahrajeme konfigurační soubory.

    $ mkdir ~/.meditor

Ve složce .meditor vytvoříme soubor configuration.properties

    $ vim ~/.meditor/configuration.properties

Do souboru configuration.properties vložíme tento obsah. Pro klíč krameriusPassword= musíme nastavit heslo do Krameria. Kramerius běží lokálně v Docker kontejneru (viz níže).

	#configuration file for module metadata editor
	#Thu May 21 08:27:29 CEST 2015
	inputQueue=/tmp/import
	identities=ldap
	dbName=meditor
	dbHost=localhost
	dbPassword=meditor
	oaiUrls=http://aleph.nkp.cz/OAI
	oaiIdPrefixes=oai:aleph.nkp.cz:
	oaiBases=SKC,NKC
	oaiRecordIdentifierLength=variable
	fedoraHost=http://fedoratest.mzk.cz/fedora
	fedoraLogin=fedoraAdmin
	fedoraPassword=fedoraAdmin
	fedoraVersion=3.6.2
	krameriusHost=http://krameriustest.mzk.cz/search
	krameriusLogin=krameriusAdmin
	krameriusPassword=***
	imageServer.url=http://imageserver/
	imageServer.known=/data/imageserver/
	imageServer.unknown=/data/imageserver/meditor/
	imageExtension=jpg, JPG, png, tiff, tif, jpeg, jp2, pdf
	localhost=on
	ocr.abbySoapUrl=http://ocr/
	z39.50Profile=
	z39.50Host=82.144.144.53
	z39.50Port =9998
	z39.50Base=

Zadáme heslo do krameria pro položku `krameriusPassword=***`. Případně upravíme další položky.

Vytvoříme soubor ldap.properties.

    $ vim ~/.meditor/ldap.properties

Do souboru ldap.properties zapíšeme tyto řádky.

	url=ldap://localhost:389
	base=dc=medit,dc=mzk,dc=cz
	userDN=dc=medit,dc=mzk,dc=cz
	loginAttribute=uid

Ve složce .meditor vytvoříme složku xml

    $ mkdir ~/.meditor/xml

Do složky `xml` nakopírujeme [tyto soubory](https://github.com/moravianlibrary/MEditor/tree/d001cd5e72ee917680b46aca6aca84014592b607/editor-common/editor-common-server/src/test/resources)  

## Docker kontejner s komponentami pro běh MEditoru
Pro snadné spuštění služeb nutných pro provoz MEditoru, využijeme nástroje [Docker](https://www.docker.com/) a [Docker-compose](https://docs.docker.com/compose/).

V domovském adresáři si vytvoříme složku medit-test-space se souborem docker-compose.yml

	$ mkdir ~/medit-docker-components

	$ cd ~/medit-docker-components

	$ vim docker-compose.yml

Do souboru docker-compose.yml vložíme tyto řádky:

    meditorPostgres:
      image: "postgres:9.3"
      environment:
      - POSTGRES_USER=meditor
      - POSTGRES_PASSWORD=meditor
      - POSTGRES_DB=meditor
      ports:
      - "5432:5432"
    ldap:
      image: nickstenning/slapd
      environment:
      -  LDAP_DOMAIN=medit.mzk.cz
      -  LDAP_ORGANISATION="MZK"
      -  LDAP_ROOTPASS=s3cr3tpassw0rd
      volumes:
      - /data/meditor/ldap/etc:/etc/ldap/slapd.d
      - /data/meditor/ldap/ldap:/var/lib/ldap/
      ports:
      - "389:389"
    phpldapadmin:
      image: windfisch/phpldapadmin
      links:
      - ldap
      environment:
      -  LDAP_HOST=ldap
      -  LDAP_BASE_DN=dc=medit,dc=mzk,dc=cz
      -  LDAP_LOGIN_DN=cn=admin,dc=medit,dc=mzk,dc=cz
      ports:
      - "444:443"

Docker kontejner spustíme příkazem:

	$ docker-compose up -d

## Vytvoření uživatele v LDAP
Podle [této stránky](https://github.com/moravianlibrary/MEditor/wiki/P%C5%99id%C3%A1v%C3%A1n%C3%AD-u%C5%BEivatel%C5%AF-v-aplikaci-phpldapadmin) je potřeba v LDAP založit nového uživatele. Bez vytvořeného uživatele aplikace po kliknutí na přihlášení vrátí chybu 404 (bug). 

## Nastavení projektu v IntelliJ IDEA

Otevřeme si IntelliJ IDEA a importujeme staženou složku projektu.

![](http://i.imgur.com/6P6Bhge.png)

Nastavíme sestavení projektu. Projekt používá Maven, přes `edit configurations...` přidáme Maven. Do pole command line napíšeme `clean install`

Build funguje pro jen pro JAVA 1.7, pro verzi 1.8 nefunguje. V Idei musíme mít pro projekt nastavenou JAVU 1.7 Další informace o build profilech jsou popsány komentáři v souboru [pom.xml](https://github.com/moravianlibrary/MEditor/blob/master/pom.xml)

Pro rychlejší build: 
* Command line: `clean install -DskipTests`
* Profiles: `dev`

![](http://i.imgur.com/Tl2tp01.png)

Spustíme build projektu

![](http://i.imgur.com/kXm2SCz.png)

Pro běh projektu přidáme v Idei`GWT configurations` takto:

-Xmx4096m -XX:MaxPermSize=512M

![](http://i.imgur.com/VNFm1ws.png)

Spustíme tuto konfiguraci.

![](http://i.imgur.com/Ac3wYqv.png)