# 5. Main Menu

## Målet

Efter lyckad inloggning ska klienten byta till en huvudmeny. I denna första version innehåller den bara Exit.

Lägg till följande case i klientens `match`:

```python
case "Main Menu":

    os.system('cls')
    print(menu + "\n")
    
    menuOptions = ["Exit"]

    for x in range(len(menuOptions)):
        print(x + 1, menuOptions[x])

    selected = int(input()) - 1
    menu = menuOptions[selected]
```

När inloggningen lyckas sätts `menu` till `Main Menu`. Nästa varv i loopen visar därför huvudmenyn.

Om användaren väljer Exit ändras `menu` till `Exit`, och Exit-caset skickar kommandot till servern.

## Varför separata menyer?

När programmet växer kan huvudmenyn få fler alternativ utan att startmenyn behöver bli mer komplicerad. Framtida menyer får ett eget `case` där logiken till menyn finns.

## Testa

1. Starta `server.py`.
2. Starta `client.py` i ett annat terminalfönster.
3. Klienten visat *Start Menu* med valen: *Log in* och *Exit*.
4. När användaren väljer *Log in* visas den menyn.
5. Om användaren anger rätt lösenord skriver klienten ut meddelandet *success*, tryck på valfri tangent för att komma vidare.
6. *Main Menu* visas med valet: *Exit*.
7. När användaren väljer *Exit* så stängs kopplingen mellan klient och server.