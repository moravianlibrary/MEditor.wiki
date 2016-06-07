Součastí standardní Docker instalace je server s LDAP a aplikace phpLDAPadmin ve které je možné vytvářet nové uživatele. Aplikaci phpLDAPadmin beží jako Docker kontejner se jménem `phpldapadmin`.
Nastavení tohoto kontejneru je v souboru [docker-compose.yml](https://github.com/moravianlibrary/MEditor/wiki/Instalace#docker-composeyml).

Kontejner `phpldapadmin` vystavuje vůči hostujícímu stroji (obvykle localhost) port 444.
K aplikci tedy přistoupíme **protokolem https** na adrese: [https://localhost:444](https://localhost:444) 

Heslo do `Ldapu` najdeme v 
[docker-compose.yml](https://github.com/moravianlibrary/MEditor/wiki/Instalace#docker-composeyml)
v nastavení kontejneru `ldap` Aktuálně nastavené heslo je: s3cr3tpassw0rd


![screen_menu](http://i.imgur.com/EeKXabO.png)

V pravém menu vybereme `Create new entry here`

![screen_default](http://i.imgur.com/SF4Ni1n.png)

Vybereme položku `default`, v menu vybereme položku person.

![screen_person](http://i.imgur.com/lKGLmWv.png)
 
Formulář person celý vyplníme a na začátku v RDN přepneme na CN.

Dáme create a potom commit.

### Přidání objectClass

1. Ve stromovém menu vlevo otevřeme uživatele `medit` 
2. Pod nadpisem objectClass (obr. dole) klikneme na odkaz `add value`
3. Ze seznamu vybereme `uidObject` a dáme mu stejnou hodnotu `medit` (musí být stejná hodnota jako `cn` v objektu person) .
4. Potvrdíme tlačítkem `Update object`.

![screen_addvalue](http://i.imgur.com/MftZbSj.png)