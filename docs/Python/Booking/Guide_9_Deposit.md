# Guide 9 – Deposit

## Översikt
I den här guiden lägger vi till möjligheten att sätta in credits på det inloggade kontot. Klienten skickar beloppet till servern. Servern kontrollerar att beloppet är större än noll och uppdaterar rätt användares saldo.

## Implementation – Klient

1. **I klientens `Main Menu`-case, där `menuOptions` skapas**, lägger vi till `"Deposit"` om alternativet inte redan finns.

    ```python
    menuOptions = [
        "Balance",
        "Deposit",
        "View Events",
        "Book Event",
        "View Bookings",
        "Exit"
    ]
    ```

2. **I klientens `match menu`, före `case _:`**, lägger vi till ett case för `"Deposit"`. Vi skapar en request-dictionary med action och belopp. `input()` returnerar en sträng, så beloppet skickas som text i JSON-meddelandet.

    ```python
    case "Deposit":
        os.system("cls")
        print(menu + "\n")

        request = {}
        request["Action"] = menu
        request["Amount"] = input("Amount: ")

        client.sendall((json.dumps(request) + "\n").encode())
    ```

3. **I samma `case "Deposit"`-block, direkt efter `sendall()`**, tar vi emot serverns svar med `clientFile.readline()` och omvandlar JSON-texten till en dictionary. Vi skriver ut meddelandet och återgår till huvudmenyn.

    ```python
        response = json.loads(clientFile.readline())
        print(response["Message"])

        menu = "Main Menu"
        input("Press any key to continue...")
    ```

## Implementation – Server

4. **I serverns `match`-sats, före `case _:`**, lägger vi till ett case för `("Deposit", True)`. `True` innebär att klienten måste vara inloggad. Servern hämtar beloppet från request-dictionaryn och omvandlar det till ett heltal med `int()`.

    ```python
    case ("Deposit", True):
        amount = int(request["Amount"])
    ```

5. **I samma `case ("Deposit", True)`-block, efter att beloppet omvandlats**, kontrollerar vi att beloppet är större än noll. Om det är giltigt ökar vi den inloggade användarens credits. Annars skickar vi ett felmeddelande.

    ```python
        if amount > 0:
            users[curUser]["Credits"] += amount
            response["Status"] = "success"
            response["Message"] = "Successfully deposited " + str(amount)
        else:
            response["Status"] = "fail"
            response["Message"] = "Failed to deposit, invalid amount: " + str(amount)

        client.sendall((json.dumps(response) + "\n").encode())
    ```

    `curUser` innehåller användarnamnet för den inloggade användaren. Därför uppdaterar servern rätt konto utan att klienten behöver skicka ett användarnamn.

## Testa
1. Logga in.
2. Välj `Deposit` och sätt in exempelvis 100 credits.
3. Prova även 0 och ett negativt tal.
4. Kontrollera saldot med `Balance` i nästa guide.

**Förbättring:** `int()` ger ett fel om användaren skriver bokstäver eller ett decimaltal. Lägg senare till `try`/`except` för att hantera felaktig inmatning.
