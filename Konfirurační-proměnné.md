### Připojení volumes

k meditoru se musí připojit dvoje úložiště
* průběžný datový adresář na importované dokumenty (není ho nutné zálohovat)
* adresář imageserveru (imageserver je obvykle na jiném serveru)

V `docker-compose.yml` by mělo být v sekci meditor:
```
volumes:
- /data/meditor:/data/meditor
- /data/imageserver:/data/imageserver
```

část před dvojtečkou je možné měnit, jedná se o adresáře kam bude MEditor ukládat soubory.

_Tip: Pokud je to možné nechte adresáře na stejném umístění, v logování jsou hodnoty zevnitř kontejneru a je přehlednější to mít sjednocené_


###  Povinné konfigurační proměnné

Pokud jste neměnili druhou část volumes v kontejneru meditor, můžete tyto hodnoty nechat nezměněné

```
imageServer.known=/data/imageserver
imageServer.unknown=/data/imageserver/meditor/
```
