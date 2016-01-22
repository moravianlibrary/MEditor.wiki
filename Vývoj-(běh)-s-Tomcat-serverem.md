Nainstalujeme a spustíme [Docker komponenty](https://github.com/moravianlibrary/MEditor/wiki/V%C3%BDvoj-s-GWT-pluginem#docker-kontejner-s-komponentami-pro-b%C4%9Bh-meditoru)

Nainstalujeme server Tomcat:

    sudo dnf install tomcat   

Idea si kopíruje do složky ~/.idea některé soubory z Tomcatu, takže nastavíme práva pro čtení.

    sudo chmod -R a+r /usr/share/tomcat/conf/*


Ve složce s instalací Tomcat serveru je potřeba přidat práva zápisu pro složky ```webapps``` a ```logs```. Jinak spuštění aplikace hlásí chybu

Protože MEdit používá SSL, v souboru server.xml odkomentujeme tyto řádky.

    sudo vim /usr/share/tomcat/conf/server.xml
        
    <Connector
           protocol="org.apache.coyote.http11.Http11Protocol"
           port="8443" maxThreads="200"
           scheme="https" secure="true" SSLEnabled="true"
           keystoreFile=".keystore" keystorePass="changeit"
           clientAuth="false" sslProtocol="TLS"/>

Je potřeba vygenerovat [SSL certifikát](https://tomcat.apache.org/tomcat-6.0-doc/ssl-howto.html), který si sami podepíšeme. Jako heslo se použije "changeit", které je výchozí pro Tomcat. Do domovského adresáře se pak zapíše soubor .keystore

    $JAVA_HOME/bin/keytool -genkey -alias tomcat -keyalg RSA


Nastavíme Tomcat pro Ideu, použijeme tyto VM options:

    -Dfile.encoding=UTF8 -Djava.awt.headless=true -Dfile.encoding=UTF8 -XX:MaxPermSize=1024m -Xms4096m -Xmx8192m

V panelu Deployment přidáme soubor meditor.war, který je ale nachází ve složce target/meditor.war


![](http://i.imgur.com/cHmLNCv.png)
