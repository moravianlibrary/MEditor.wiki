# Nastavní projektu v IntelliJ IDEA
Stáhneme se zdrojové kódy z Gitu:
`git clone https://github.com/moravianlibrary/MEditor.git`

Do IDEI importujeme staženou složku projektu.

Nastavíme sestavení projektu. Projekt používá Maven, přes `edit configurations...` přidáme Maven. Do pole command line napíšeme `clean install`

![](http://i.imgur.com/Tl2tp01.png)

Pro běh projektu přidáme `GWT configurations` takto:
![](http://i.imgur.com/VNFm1ws.png)

V domácím adresáři se nachází složka .meditor, která obsahuje kofigurační soubory.

    $ vim ~/.meditor/configuration.properties

Do souboru vložíme `configuration.properties` tento obsah. Pro klíč krameriusPassword= musíme nastavit heslo do Krameria. Kramerius běží lokálně v Docker kontejneru, více informací níže.

	#configuration file for module metadata editor
	#Thu May 21 08:27:29 CEST 2015
	inputQueue=/home/rumanekm/.meditor/import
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
