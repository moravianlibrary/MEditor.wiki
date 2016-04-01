Kroky nutné pro sestavení a běh Editoru

#yaz4j
Editor používá protokol z39.50 k vyhledání metadat. Protokol z39.50 používá knihovnu Yaz4j. Yaz4j je JAVA knihovna nad C++ knihovnou (Zoom API). Více informací je popsáno [zde](http://www.indexdata.com/yaz4j)

Pro běh editoru je nutné mít C++ knihovnu (Zoom API) na JAVA class-path. Tato knihovna je v linuxu .so soubor.

.so soubor dostaneme na class-path takto:

* pro CentOs stačí nainstalovat rpm balíček yaz4j (.so soubor bude nastaven na PATH) Více [zde](https://github.com/indexdata/yaz4j#linux-centos)

* pokud pro náš Linux nemám balíček yaz4j se .so souborem, je nutné yaz4j [zkompilovat ze zdrojového kódu](https://github.com/indexdata/yaz4j#compilation-on-centosrhel).