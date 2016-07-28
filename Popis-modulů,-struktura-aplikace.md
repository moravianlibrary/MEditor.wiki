# Moduly

Třída [ServerModule](https://github.com/moravianlibrary/MEditor/blob/e036fbedea33a88c3528bf52c808a09826b463df/editor-webapp/src/main/java/cz/mzk/editor/server/guice/ServerModule.java#L232-L232) spojuje metody klienta na metody serveru. Např. řádek 

`bindHandler(ScanFolderAction.class, ScanFolderHandler.class);`

 spojuje třídu ScanFolderAction (klient) s třídou [ScanFolderHandler](https://github.com/moravianlibrary/MEditor/blob/e036fbedea33a88c3528bf52c808a09826b463df/editor-common/editor-common-server/src/main/java/cz/mzk/editor/server/handler/ScanFolderHandler.java) (server)

Klient vytvoří objekt [ScanFolderAction](https://github.com/moravianlibrary/MEditor/blob/e036fbedea33a88c3528bf52c808a09826b463df/editor-creation/src/main/java/cz/mzk/editor/client/presenter/CreateStructurePresenter.java#L534-L534), který pomocí RPC zavolá metodu [execute](https://github.com/moravianlibrary/MEditor/blob/e036fbedea33a88c3528bf52c808a09826b463df/editor-common/editor-common-server/src/main/java/cz/mzk/editor/server/handler/ScanFolderHandler.java#L121-L121) třídy ScanFolderHandle. Výsledek volání serveru je vrácen klientovi pomocí [callbacku](https://github.com/moravianlibrary/MEditor/blob/e036fbedea33a88c3528bf52c808a09826b463df/editor-creation/src/main/java/cz/mzk/editor/client/presenter/CreateStructurePresenter.java#L542)

## editor-creation

Akce navázána na tlačítko "vytvořit objekt" - [createAction](https://github.com/moravianlibrary/MEditor/blob/master/editor-creation/src/main/java/cz/mzk/editor/client/view/CreateStructureView.java#L1735) a 
[createObjects](https://github.com/moravianlibrary/MEditor/blob/e036fbedea33a88c3528bf52c808a09826b463df/editor-creation/src/main/java/cz/mzk/editor/client/presenter/CreateStructurePresenter.java#L1415-L1415)

