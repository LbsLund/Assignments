# Guide 2 – Main Menu

## Målet
Bygg ett menysystem på klientsidan med en lista och en loop. I den här guiden visas Main Menu, övriga menyer implementeras senare.

### OS och 'cls'

Klientkoden använder:

```python
import os
os.system('cls')
```

- `os` är en Python-modul för funktioner som samverkar med operativsystemet.
- `system()` kör ett kommando via operativsystemets kommandotolk.
- `cls` rensar terminalfönstret i Windows.

Det påverkar bara terminalens utseende – inte anslutningen eller programmets data. På macOS och Linux används normalt `clear` i stället.

### Variabel som håller reda på menyn
```python
menu = "Main Menu"
```

### Lista med menyval
```python
menuOptions = ["Balance", "Deposit", "View Events",
               "Book Event", "View Bookings", "Exit"]
```
Varje menyval är en sträng i listan. Det gör det enkelt att lägga till eller ändra alternativ.

### Skriv ut alternativen
```python
for x in range(len(menuOptions)):
    print(x + 1, menuOptions[x])
```
`range(len(menuOptions))` ger listans index. Eftersom index börjar på 0 skriver vi `x + 1` så att användaren ser menyval från 1.

### Läs användarens val
```python
selected = int(input("Select option: ")) - 1
menu = menuOptions[selected]
```
Vi drar bort 1 eftersom användarens val börjar på 1 medan listans index börjar på 0.

## 1.Klient
Det är klienten som ansvara för användargränssnittet. Därför är det klienten som håller reda på vilken meny som ska visas, hur de ser ut och vilka alternativ som finns. Servern behöver inte veta något om menyerna. Lägg till kod för *Main Menu* i klienten. 

1. För att tömma konsollen mellan varje meny använder vi `os.system('cls')` i Windows. för att det ska fungera behöver vi importera `os`-modulen. Import ska stå överst i filen, tillsammans med övriga imports.

    ```python
    import os
    ```

2. Skapa en stäng-variabel och en meny-loop som ska hålla koll på vilken meny som ska visas. Strängvariabeln `menu` håller reda på vilken meny som ska visas och loopen kör så länge `menu` inte är en tom sträng. Loopen ska ligga efter koden där klienten ansluter till servern och innan klienten stängs.

    ```python
    menu = "Main Menu"
    while menu:
    ```
3. Skapa en `match`-sats som väljer vilken meny som ska visas baserat på värdet i `menu`. Match-satsen ska ligga inuti loopen och indenteras ett steg.

    ```python
        match menu:
    ```
5. Skapa ett `case` för *Main Menu*. Koden som ska köras när *Main Menu* visas ska indenteras ett steg för att tillhöra `match`-satsen.

    ```python
    case "Main Menu":
    ```
6. I `case`-blocket rensar vi konsollen med `os.system('cls')`. Sedan skriver vi ut namnet på menyn och gör en tom rad.

    ```python
    os.system("cls")
    print(menu + ":\n")
    ```

7. Skapa en lista med menyvalen som ska visas i *Main Menu*. Listan ska ligga i `case`-blocket. Skapa sedan en `for`-loop som skriver ut menyvalen med nummer. På grund av nollindexeringen i listor behöver vi addera 1 till indexet när vi skriver ut menyvalen.

    ```python
    menuOptions = ["View Events", "Exit"]

    for x in range(len(menuOptions)):
        print(x + 1, menuOptions[x])
    ```

8. Läs in användarens val med `input()`. Eftersom `input()` returnerar en sträng omvandlar vi den till ett heltal med `int()`. Vi drar bort 1 från användarens val eftersom listans index börjar på 0. 

    ```python
    selected = int(input("Select option: ")) - 1
    ```
8. Använd det valda indexet för att hämta menyvalet från listan och spara det i variabeln `menu`. Då kommer loopen att visa den valda menyn i nästa iteration.

    ```python
    menu = menuOptions[selected]
    ```
9. Skapa ett default-`case`. Det gör vi med hjälp av `case _:`, koden i detta case kommer att köras om menyvalet inte matchar något annat case. Töm konsollen, skriv ut att menyvalet inte är implementerat. 

    ```python
    case _:

        os.system("cls")
        print("Menu:",  menu, "not yet implemented.")
    ```
10. I er default-`case` sätter ni `menu` till *Main Menu* och vänta på input från användaren.

    ```python
    menu = "Main Menu"
    input("Press any key to continue...")
    ```

## 2. Testa
Prova att välja olika alternativ. I nuvarande version är inte övrig menyer implementerade, men kolla så att vald meny-namn skrivs ut som `not yet implemented`.
