Cesnet popisuje [kroky pro pro vytvoření certifikátu](https://pki.cesnet.cz/cs/st-guide-tcs-server2.html).

## Konfigurační souboru pro MZK
Je možné si nechat vygenerovat konfigurační soubor. Generátor konfiguračního souboru [https://tcs.cesnet.cz/rcf/](https://tcs.cesnet.cz/rcf/).


####Vygenerovaný konfigurační soubor:
	# Toto je konfigurační soubor určený pro vygenerování žádosti o certifikát
	# pomocí OpenSSL.
	#
	# V případě, že jsou uvedené údaje v pořádku, uložte tento soubor
	# na lokální disk (např. pod jménem 'server-req.cfg').
	#
	# Žádost o certifikát vygenerujete příkazem
	#
	# openssl req -new -keyout serverkey.pem -out serverreq.pem -config server-req.cfg
	#
	# Soukromý klíč bude vygenerován do souboru serverkey.pem
	# Žádost o certifikát bude vygenerována do souboru serverreq.pem
	#
	# Soubor serverreq.pem následně použijte při žádosti o certifikát
	# na stránce
	#
	# https://tcs.cesnet.cz/req/
	#
	# Podrobnější dokumentaci najdete na stránkách
	#
	# http://pki.cesnet.cz/cs/st-tcs-csr.html
	#


	default_bits		= 2048
	distinguished_name	= req_distinguished_name
	string_mask		= nombstr
	prompt			= no
	req_extensions		= req_ext

	[req_distinguished_name]
	countryName		= CZ
	organizationName	= Moravská zemská knihovna v Brně
	commonName		= kramerius.mzk.cz


	[req_ext]
	subjectAltName		= @san

	[san]
	DNS.0			= kramerius.mzk.cz
	DNS.1			= medit.mzk.cz
	DNS.2			= editor.staff.mzk.cz

#### Vytvoření žádosti o certifikát

    $ openssl req -new -nodes -keyout serverkey.pem -out serverreq.pem -config server-req.cfg

* serverkey.pem - náš vytvořený soukromý klíč
* server-req.cfg - konfigurační soubor
* serverreq.pem - vytvořená žádost o cerfitikát (asi veřejný klíč)
* Přepínač _-nodes_ zajistí, že privátní klíč nebude zašifrován.

Soubor _serverreq.pem_ vložíme do formuláře na Cesnetu, za nějakou dobu nám vygenerují certifikát, který si stáhneme přes odkaz v mailu. Odkaz ke stažení souboru je již v mailu s potvrzením žádosti (další mail nepřijde).

## Instalace certifikátu v Javě (Tomcat)

Je potřeba potřeba vytvořit "úložiště klíčů" Java keystore. Potřebujeme náš soukromý klíč, kořenový certifikát CA a podepsaný certifikát.

Zde najdeme [kořenové certifikáty](https://pki.cesnet.cz/cs/ch-tcs-ssl-ca-3-crt-crl.html). Stáhneme celý řetěz certifikátů. V tomto řetězu jsou obsaženy oba certifikáty.

### Import certifikátu a soukromého klíče do Java keystore
K importu certifikátů do keystore se používá program keytool. Keytool ale neumí importovat soukromý klíč. Použijeme tento [postup](http://stackoverflow.com/a/8224863/1303387)

#### 1. Převod x509 certifikátu a soukromého klíče na pkcs12 soubor

    $ openssl pkcs12 -export -in servercert.pem -inkey serverkey.pem -out server.p12 -name meditcert -CAfile chain_TERENA_SSL_CA_3.pem -caname root -chain

* servercer.pem - podepsaný certifikát
* serverkey.pem - soukromý klíč
* server.p12 - výstupní pkcs12 soubor
* chain_TERENA_SSL_CA_3.pem - řetěz kořenových a mezilehlých certifikátů CA

#### 2. Převod pksc12 souboru na JAVA keystore

    $ keytool -importkeystore -deststorepass [changeit] -destkeypass [changeit] -destkeystore .keystore -srckeystore server.p12 -srcstoretype PKCS12 -srcstorepass [changeit] -alias meditcert

Je potřeba změnit heslo [changeit]
* .keystore - Java keystore soubor
* server.p12 - vstupn9 pkcs12 soubor

### Nastavení Tomcat serveru

Soubor _.keystore_ nahrajeme do složky /root (jiná složka se dá nastavit v _server.xml_ - viz dále)

Otevřeme soubor _sever.xml_

    $ vim $CATALINA_HOME/conf/server.xml

V souboru _server.xml_ odkomentujeme tyto řádky.

	<Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
		       maxThreads="150" SSLEnabled="true" scheme="https" secure="true"
		       clientAuth="false" sslProtocol="TLS"
		       keystoreFile="/root/.keystore"
		       keystorePass="changeit" />

 Nastavíme heslo k souboru _.keystore_ (které jsme zadávali dříve). Restartujeme Tomcat. [Více o nastavení Tomcatu](https://support.comodo.com/index.php?/Default/Knowledgebase/Article/View/646/17/)