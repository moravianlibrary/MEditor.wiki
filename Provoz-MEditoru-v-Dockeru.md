**Tip:** Meditor slouží k editaci a vytváření dokumentů v úložiště Fedora Commons. Nad tímto úložištěm je možné provozovat prezentační systém Kramerius, který je možné také prozovat v Dockeru, viz [Provoz Krameria v Dockeru](https://github.com/moravianlibrary/kramerius/wiki/Provoz-Krameria-v--Dockeru)

**Poznámka:** V MEditoru je nyní distribuován s interním imageserverem IIPImage. Systémovější by bylo mít tuto komponentu přibalenou u Krameria nebo jako zvláštní server, ale bohužel to není v současné době možné. V budoucnu bude vyřešeno a migrace dat bude velmi jednoduchá.

**Výhody použití Dockeru**

Celá instalace MEditoru je zabalená v kontejneru a nemusíte se tedy starat o různé prerekvizity a závislosti. Kontejner obsahuje otestované prostředí a vše, co je nutné pro stabilní běh digitální knihovny. Pokud se v kontejneru provedou nějaké změny (aktualizace, úpravy), stačí použít příkazu `pull` a všechny změny se obratem projeví ve vaší instalaci. Díky celkovému konceptu řešení je migrace, zálohování a obnova systému velmi rychlá a jednoduchá.

Doporučujeme použít Ubuntu server verze 14.04 LTS.

**Příprava OS**
Připravte si server, který by měl mít parametry dostatečné pro běh MEditoru (4 GB RAM+, 2 jádra+, HDD 20 GB). Ideální bude, pokud budete mít k dispozici další dva disky. Na prvním budou uloženy konfigurační soubory MEditoru a průběžné úložiště pro import dat. Na druhém větším disku budou uložena obrazová data image serveru (jeho velikost zvolte s ohledem na velikost vaší sbírky).
Oba dva disku naformátujte na EXT4 a na konci instalace je připojte k adresářum /meditor-data/ a /imageserver-data/.

K tomuto serveru přiřaďte doménové jméno, např. `editor.example.com` a alias `imageserver.example.com`.

**Instalace Dockeru**:
Ačkoliv je Docker součástí oficiálního repozitáře Ubuntu, je tato verze příliš zastaralá. Aktuální Docker nainstalujete příkazem:
`curl -s https://get.docker.io/ubuntu/ | sudo sh`

**MEditor se spustí příkazem:**
`docker run -v /meditor-data:/meditor-data -v /imageserver-data:/imageserver-data  -t -i -p 8080:8080 -p 80:80 -p 443:443 -p 8001:8000 martinrumanek/meditor-iipsrv /initData.sh`

Defaultní login a heslo je medit/medit.


**Konfigurace MEditoru**
Nyní je nutné MEditor nakonfigurovat. Konfigurační souboury se nachází v adresáři `/meditor-data/.meditor`, v tomto adresáři otevřete soubor configuration.properties a změňte následující direktivy:
* fedoraHost
* fedoraLogin
* fedoraPassword
* fedoraVersion
* krameriusHost
* krameriusLogin
* krameriusPassword
* hostname - zde vložte doménové jméno meditoru
* imageServer.url - zde vložte doménový alias pro imageserver, následovaný řetězcem /imageserver/


