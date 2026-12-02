# Guide 2 – Main Menu

## Målet
Bygg ett menysystem på klientsidan med en lista och en loop. I den här guiden visas Main Menu, men menyvalen är ännu inte kopplade till funktioner.

## 1 os och cls

Klientkoden använder:

```python
import os
os.system('cls')
```

- `os` är en Python-modul för funktioner som samverkar med operativsystemet.
- `system()` kör ett kommando via operativsystemets kommandotolk.
- `cls` rensar terminalfönstret i Windows.

Det påverkar bara terminalens utseende – inte anslutningen eller programmets data. På macOS och Linux används normalt `clear` i stället.

## 2. Variabel som håller reda på menyn
```python
menu = "Main Menu"
```

## 3. Lista med menyval
```python
menuOptions = ["Balance", "Deposit", "View Events",
               "Book Event", "View Bookings", "Exit"]
```
Varje menyval är en sträng i listan. Det gör det enkelt att lägga till eller ändra alternativ.

## 4. Skriv ut alternativen
```python
for x in range(len(menuOptions)):
    print(x + 1, menuOptions[x])
```
`range(len(menuOptions))` ger listans index. Eftersom index börjar på 0 skriver vi `x + 1` så att användaren ser menyval från 1.

## 5. Läs användarens val
```python
selected = int(input("Select option: ")) - 1
menu = menuOptions[selected]
```
Vi drar bort 1 eftersom användarens val börjar på 1 medan listans index börjar på 0.

## 6. Klient - Main Menu
Det är klienten som ansvara för användargränssnittet. Därför är det klienten som håller reda på vilken meny som ska visas, hur de ser ut och vilka alternativ som finns. Servern behöver inte veta något om menyerna. Lägg till kod för *Main Menu* i klienten. Import ska stå överst i filen, tillsammans med övriga imports.

```python
import os
```

Meny-loopen ligger efter att koden där klienten ansluter till servern och tar emot ett svar. Den ska ligga innan klienten stängs.

```python
menu = "Main Menu"
while menu:
    match menu:
        case "Main Menu":
            os.system("cls")
            print(menu + "\n")
            menuOptions = ["View Events", "Exit"]

            for x in range(len(menuOptions)):
                print(x + 1, menuOptions[x])

            selected = int(input("Select option: ")) - 1
            menu = menuOptions[selected]

        case _:
            print("Menu:",  menu, "not yet implemented.")
            menu = "Main Menu"
            input("Press any key to continue...")
```

`while menu` fortsätter så länge `menu` inte är en tom sträng. Alternativen går ännu tillbaka till Main Menu eftersom funktionerna kommer senare.

## Testa
Prova att välja olika alternativ. I nuvarande version är inte övrig menyer implementerade, men kolla så att vald meny-namn skrivs ut som `not yet implemented`.
