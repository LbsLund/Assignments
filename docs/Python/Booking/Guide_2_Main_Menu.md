# Guide 2 – Main Menu

## Översikt
I den här guiden bygger vi ett menysystem på klientsidan. Menyerna visas i terminalen och användaren kan välja mellan olika alternativ. Menyerna är inte implementerade på serversidan, utan det är klienten som håller reda på vilken meny som ska visas och vilka alternativ som finns. Servern behöver inte veta något om menyerna. I den här guiden visas Main Menu, övriga menyer implementeras senare.

### OS

Klientkoden använder:

```python
import os
os.system('cls')
```

- `os` är en Python-modul för funktioner som samverkar med operativsystemet.
- `system()` kör ett kommando via operativsystemets kommandotolk.
- `cls` rensar terminalfönstret i Windows.

Det påverkar bara terminalens utseende – inte anslutningen eller programmets data. På macOS och Linux används normalt `clear` i stället.

### Lista med menyval
Varje menyval är en sträng i listan. Det gör det enkelt att lägga till eller ändra alternativ.

```python
menuOptions = ["Balance", "Deposit", "View Events",
               "Book Event", "View Bookings", "Exit"]
```

### Skriv ut alternativen
`range(len(menuOptions))` ger listans index. Eftersom index börjar på 0 skriver vi `x + 1` så att användaren ser menyval från 1.

```python
for x in range(len(menuOptions)):
    print(x + 1, menuOptions[x])
```

### Läs användarens val
Vi drar bort 1 eftersom användarens val börjar på 1 medan listans index börjar på 0.

```python
selected = int(input("Select option: ")) - 1
menu = menuOptions[selected]
```

## Implementation - Klient

Det är klienten som ansvara för användargränssnittet. Därför är det klienten som håller reda på vilken meny som ska visas, hur de ser ut och vilka alternativ som finns. Servern behöver inte veta något om menyerna. Lägg till kod för *Main Menu* i klienten. 

1. För att tömma konsollen mellan varje meny använder vi `os.system('cls')` i Windows. för att det ska fungera behöver vi importera `os`-modulen. Import ska stå överst i filen, tillsammans med övriga imports.

    ```python
    import os
    ```

2. Efter att klienten anslutit till servern skapa en stäng-variabel och en meny-loop som ska hålla koll på vilken meny som ska visas. Strängvariabeln `menu` håller reda på vilken meny som ska visas och loopen kör så länge `menu` inte är en tom sträng.

    ```python
    menu = "Main Menu"
    while menu:
    ```
3. I blocket (indentering) för meny-loopen skapar vi en `match`-sats som väljer vilken meny som ska visas baserat på värdet i `menu`-variabeln. 

    ```python
    match menu:
    ```
5. I blocket (indentering) för `match`-satsen skapar vi ett `case` för *Main Menu*. När variabeln `menu`har värdet *Main Menu* kommer koden i detta `case`-block att köras.

    ```python
    case "Main Menu":
    ```

6. Överst i `case`-blocket (indentering) rensar vi konsollen med `os.system('cls')`. Sedan skriver vi ut namnet på menyn och gör en tom rad.

    ```python
    os.system("cls")
    print(menu + ":\n")
    ```

7. I `case`-blocket, efter att meny-namnet skrivits ut skapar vi en lista med de menyval som ska visas i *Main Menu*. Skapa sedan en `for`-loop som skriver ut menyvalen med nummer. På grund av nollindexeringen i listor behöver vi addera 1 till indexet när vi skriver ut menyvalen.

    ```python
    menuOptions = ["View Events", "Exit"]

    for x in range(len(menuOptions)):
        print(x + 1, menuOptions[x])
    ```

8. I `case`-blocket, efter for-loopen läser vi in användarens val med hjälp av `input()`. Eftersom `input()` returnerar en sträng omvandlar vi den till ett heltal med `int()`. Vi drar bort 1 från användarens val eftersom listans index börjar på 0. 

    ```python
    selected = int(input("Select option: ")) - 1
    ```
8. I `case`-blocket, efter vi läst in rätt siffra använder vi den som index för att hämta rätt menyval. Vi sparar menyvalet i variabeln `menu`. Det gör att meny-loopen visa den valda menyn i nästa iteration.

    ```python
    menu = menuOptions[selected]
    ```

9. I `match`-blocket skapar vi ett default-`case`. Det gör vi med hjälp av `case _:`, koden i detta case kommer att köras om menyvalet inte matchar något annat case. Töm konsollen, skriv sedan ut att menyvalet inte är implementerat. 

    ```python
    case _:

        os.system("cls")
        print("Menu:",  menu, "not yet implemented.")
    ```

10. I default-`case`-blocket efter att vi skrivit ut att menyn inte är implementerad sätter ni `menu` till *Main Menu* och vänta på input från användaren.

    ```python
    menu = "Main Menu"
    input("Press any key to continue...")
    ```

## 2. Testa
Prova att välja olika alternativ. I nuvarande version är inte övrig menyer implementerade, men kolla så att vald meny-namn skrivs ut som `not yet implemented`.
