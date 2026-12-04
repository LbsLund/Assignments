# Guide 6 – View Bookings

## Översikt
I den här guiden lägger vi till möjligheten att visa bokningar för ett namn. Servern söker igenom bokningsdictionaryn och skickar tillbaka de bokningar som matchar. Klienten summerar biljettantalet med `sum()`.

### Dictionary comprehension
En *dictionary comprehension* används för att skapa en ny dictionary utifrån en befintlig dictionary. Vi använder den för att välja ut bokningar som tillhör ett visst namn.

```python
userBookings = {
    event: tickets
    for (user, event), tickets in bookings.items()
    if user == name
}
```

### sum()
`sum()` summerar talen i en lista. Exempelvis ger `sum([2, 3])` resultatet `5`.

## Implementation – Server

1. **I serverns `match`-sats, före `case _:`**, lägger vi till ett case för `"View Bookings"`. Vi hämtar namnet från request-dictionaryn och skapar en ny dictionary med de bokningar som har samma namn.

    ```python
    case ("View Bookings", True):
        name = request["Name"]

        userBookings = {
            event: tickets
            for (user, event), tickets in bookings.items()
            if user == name
        }
    ```

2. **I samma `case ("View Bookings", True)`-block, efter att `userBookings` har skapats**, lägger vi dictionaryn i svarets `"Message"` och skickar svaret som JSON-text. `\n` markerar slutet på meddelandet.

    ```python
        response["Status"] = "success"
        response["Message"] = userBookings
        client.sendall((json.dumps(response) + "\n").encode())
    ```

## Implementation – Klient

3. **I klientens `Main Menu`-case, där `menuOptions` skapas**, lägger vi till `"View Bookings"` om alternativet inte redan finns.

    ```python
    menuOptions = [
        "View Events",
        "Book Event",
        "View Bookings",
        "Exit"
    ]
    ```

4. **I klientens `match menu`, före `case _:`**, lägger vi till ett case för `"View Bookings"`. Vi skapar en request-dictionary med action och frågar efter namnet som bokningarna ska sökas på. Sedan skickar vi requesten som JSON.

    ```python
    case "View Bookings":
        os.system("cls")
        print(menu + "\n")

        request = {"Action": menu}
        request["Name"] = input("Name: ")
        client.sendall((json.dumps(request) + "\n").encode())
    ```

5. **I samma `case "View Bookings"`-block, direkt efter `sendall()`**, tar vi emot svaret med `clientFile.readline()` och omvandlar JSON-texten till en dictionary.

    ```python
        response = json.loads(clientFile.readline())
    ```

6. **I samma `case "View Bookings"`-block, efter att svaret tagits emot**, kontrollerar vi om dictionaryn innehåller några bokningar. Om den gör det går vi igenom bokningarna. `sum(tickets)` räknar ihop alla biljettantal för det aktuella eventet. Om dictionaryn är tom skriver vi ut att inga bokningar hittades.

    ```python
        if response["Message"]:
            for event, tickets in response["Message"].items():
                print("Event:", event, "Tickets booked:", sum(tickets))
        else:
            print("No bookings found.")

        menu = "Main Menu"
        input("Press any key to continue...")
    ```

## Testa
1. Boka 2 biljetter till `Event1`.
2. Boka ytterligare 3 biljetter till `Event1` med samma namn.
3. Välj `View Bookings` och ange samma namn.
4. Klienten ska visa totalt 5 bokade biljetter till `Event1`.

**Säkerhetsförbättring:** I exempelkoden frågar klienten efter ett namn. Då kan en användare försöka visa någon annans bokningar. När inloggningen finns bör servern i stället använda `name = curUser`.
