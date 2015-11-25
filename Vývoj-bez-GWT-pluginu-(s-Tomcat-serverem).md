Nainstalujeme server Tomcat:

    sudo dnf install tomcat   

Idea si kopíruje do složky ~/.idea některé soubory z Tomcatu, takže nastavíme práva pro čtení.

    sudo chmod -R a+r /usr/share/tomcat/conf/*

Protože MEdit používá SSL, v souboru server.xml odkomentujeme tyto řádky.

    sudo vim /usr/share/tomcat/conf/server.xml
        
    <Connector port="8443" protocol="org.apache.coyote.http11.Http11Protocol"
               maxThreads="150" SSLEnabled="true" scheme="https" secure="true"
               clientAuth="false" sslProtocol="TLS" />

Je potřeba vygenerovat [SSL certifikát](https://tomcat.apache.org/tomcat-6.0-doc/ssl-howto.html), který si sami podepíšeme. Jako heslo se použije "changeit", které je výchozí pro Tomcat. Do domovského adresáře se pak zapíše soubor .keystore

    $JAVA_HOME/bin/keytool -genkey -alias tomcat -keyalg RSA


Tomcat pro Ideu se nastaví takto:
![](http://i.imgur.com/cHmLNCv.png)