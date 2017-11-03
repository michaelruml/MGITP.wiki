Úkol pro tento týden bude mít dvě části – instalaci vývojového prostředí a samotné programování

# Instalace prostředí

1) Stáhni nejnovější verzi Pythonu – [https://www.python.org/downloads/](https://www.python.org/downloads/) – a nainstaluj.

**DŮLEŽITÉ:** Na první obrazovce instalace Pythonu nezapomeň zatrhnout "Add Python 3.6 to PATH"

![path](https://raw.githubusercontent.com/pan-kumrd/MGITP/308cd19a80d9e2cb8738fe37860b73b022dc2ccb/path.PNG)


2) Stáhni a nainstaluj Visual Studio Code: [https://code.visualstudio.com/download](https://code.visualstudio.com/download)

3) Otevři VS Code. V něm otevři Extensions tab nalevo `Shift+Ctrl+x`
4) Ve vyhledávacím poli vlevo nahoře dej hledat "python"
5) Nainstaluj to první, co ti to nabídne

S trochou štěstí bys teď měl mít funkční prostředí. Jak to vyzkoušet:

1) Někde v počítači si vytvoř prázdnou složku, pojmenuj ji třeba `testProject`
2) Ve VS Code jdi to File->Open Folder a otevři tu složku
3) File->New File
4) Soubor hned ulož, např jako test.py (přípona je důležitá). Ulož jej do vytvořené složky
5) Otevře se ti prázdný editor, napiš nějaký jednoduchá příkaz. Třeba `print("HUEHUEHUEHUEHEUHUEHUEHUEHUE")`
6) Přepni se do Explorer tabu `Ctrl+Shift+E`
7) V pravém sloupci klikni na tvůj soubor `test.py` pravým a dej `Run Python file in Terminal`
8) dole by se ti měl otevří terminál a provést příkaz, který jsi v bodě 5 napsal

Pokud se vše podařilo, gratuluji! Tu nudnější část máš za sebou

# Program

Založ si program registrace.py. Program nechá uživatele, aby si zvolil uživatelské jméno a heslo. Heslo jej nechej zadat dvakrát a ověř, že jej uživatel zadal dvakrát stejně. V opačném případě vypište varování, že hesla nejsou stejná. Při prvním zadávání ověřte, že heslo je bezpečné, což v tomto případě znamná, že je delší než 8 znaků.

## Co dělat, když to nefunguje a terminál vypisuje chybu

Zkus následující kroky (v tomto pořadí):
1) Pořádně si přečti chybu a zkus se zamyslet, co tím je myšleno (nápověda – "invalid syntax" znamená, že tam máš překlep nebo jsi nedodržel správný vzor příkazu)
2) Projeď si cheat sheet a zkontroluj, že jsi vše opravdu napsal správně
3) Hoď poslední řádek chyby do Googlu
4) Napiš mi :)