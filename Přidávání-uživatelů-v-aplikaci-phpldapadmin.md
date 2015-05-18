Součastí standardní Docker instalace je server s LDAP a aplikace phpLDAPAdmin ve které je možné vytvářet nové uživatele.

Aplikaci phpldapadmin je spuštěna na portu 444. Pustíme ji tedy na adrese https://adresaeditoru/phpldapadmin:444.

![screen_menu](http://i.imgur.com/EeKXabO.png)

V pravém menu vybereme `Create new entry here`

![screen_default](http://i.imgur.com/SF4Ni1n.png)

Vybereme položku `default`, v menu vybereme položku person.

![screen_person](http://i.imgur.com/lKGLmWv.png)
 
Formulář person celý vyplníme a na začátku v RDN přepneme na CN.

Dáme create a potom commit.

![screen_addvalue](http://i.imgur.com/MftZbSj.png)
Následně ještě musíme vytvořenou položku otevřít a přidat ji uuidObject pomocí `Add Value`, tam vybereme uidObject a dáme ji stejnou hodnotu jako byla cn v objektu person.
