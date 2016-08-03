# Run/Debug Configuration 

V Idei přidáme *Maven* Run/debug configuration. 

* Working directory: `<modul-s-naším-testem>`
* Comand line: `-DforkMode=never -Dtest=<jméno-testu> test`

Argument `-DforkMode=never` zajistí, že přímé debugování maven testu (bez nutnosti Remote debugu) Více [zde](http://stackoverflow.com/a/13928341/1303387).

`<jméno-testu>` je název třídy (= název souboru) s testem.

Více o spouštění testů [zde](http://maven.apache.org/surefire/maven-surefire-plugin/examples/single-test.html)