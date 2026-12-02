# 2. Start Menu

## Målet

Klienten ska visa en meny med alternativen Log in och Exit. Variabeln `menu` håller reda på vilken meny som ska visas.

Lägg till efter att klienten tagit emot välkomstmeddelandet:

```python
menu = "Start Menu"
while menu:

    match menu:

        case "Start Menu":

            os.system('cls')
            print(menu + "\n")

            menuOptions = ["Log in", "Exit"]

            for x in range(len(menuOptions)):
                print(x + 1, menuOptions[x])

            selected = int(input()) - 1
            menu = menuOptions[selected]
```
## Menyval
Menyvalen görs med hjälp av en lista. Valen användaren har sparas i listan, användaren skriver sedan en siffra för att göra sitt val. Tänk på att användarens val behöver anpassa till listans nollindexering.
```python
    menuOptions = ["Log in", "Exit"]

    for x in range(len(menuOptions)):
        print(x + 1, menuOptions[x])

    selected = int(input()) - 1
    menu = menuOptions[selected]
```

- Listan *menuOptions* håller de menyval som ska visas.
- Loopen skriver ut menyvalen till konsolen.
- En lista i Python är nollindexerad, därför adderar vi 1 till x för att få valen att börja på 1.  
    Utskrift:  
    `1. Log in (index 0)`  
    `2. Exit (index 1)`
- Användarens input sparas i heltalsvariabeln *selected*, 1 subtraheras från variabeln för att anpassa valet till listans nollindexering.
- Variabeln *menu* får ett värde från listan med hjälp av variabeln *selected*.  
### Exempel: 
1. Användaren skriver siffran 2 som sitt val
2. Valet subtraheras den med 1, differensen blir 1 `2 - 1 = 1`
3. Resultatet av subtraktionen sparas i variabeln *selected*.
4. Variabeln *selected* används som index i listan *menuOptions* för att ge värde år variabeln *menu*. Variabeln *selected* har värde 0, *menu* får därför värdet `Exit`.


## Hur fungerar `match`?

`match` jämför värdet i `menu` med olika `case`. När ett case passar körs dess kod.  

Exempel:
```python
match menu:
    case "Start Menu":
        # Visa startmenyn
    case "Log in":
        # Hantera inloggning
    case "Exit":
        # Avsluta
```

När användaren väljer ett alternativ ändras `menu`. Nästa varv i loopen kör det case som passar det nya värdet.

## Varför match?

Det går också att använda `if`, `elif` och `else`. `match` kan däremot göra menystrukturer tydliga när det finns många alternativ och olika programlägen.

På klienten används `match` för att styra användargränssnittet och vilket flöde programmet ska följa.

## OS

Klienten använder:

```python
import os
os.system('cls')
```

- `os` är en Python-modul för funktioner som samverkar med operativsystemet.
- `system()` kör ett kommando via operativsystemets kommandotolk.
- `cls` rensar terminalfönstret i Windows.

Det påverkar bara terminalens utseende – inte anslutningen eller programmets data. På macOS och Linux används normalt `clear` i stället.

## Testa

1. Starta `server.py`.
2. Starta `client.py` i ett annat terminalfönster.
3. Klienten visat *Start Menu* med valen: *Log in* och *Exit*.
4. Användaren kan välja ett alternativ, men inget mer händer.
5. Inga nya menyer visas ännu, det kommer i senare guider!


