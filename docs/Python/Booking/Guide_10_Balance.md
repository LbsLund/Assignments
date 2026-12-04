# Guide 10 – Balance

## Översikt
I den här guiden lägger vi till möjligheten att visa den inloggade användarens saldo. Klienten behöver bara skicka vilken action som önskas. Servern vet redan vem som är inloggad genom variabeln `curUser`.

## Implementation – Klient

1. **I klientens `Main Menu`-case, där `menuOptions` skapas**, kontrollerar vi att `"Balance"` finns med som ett menyval.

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

2. **I klientens `match menu`, före `case _:`**, lägger vi till ett case för `"Balance"`. Vi skapar en request-dictionary som innehåller action och skickar den till servern som JSON-text.

    ```python
    case "Balance":
        os.system("cls")
        print(menu + "\n")

        request = {"Action": menu}
        client.sendall((json.dumps(request) + "\n").encode())
    ```

3. **I samma `case "Balance"`-block, direkt efter `sendall()`**, tar vi emot serverns svar med `clientFile.readline()`. Därefter omvandlar vi JSON-texten till en dictionary, skriver ut meddelandet och återgår till huvudmenyn.

    ```python
        response = json.loads(clientFile.readline())

        print(response["Message"])
        menu = "Main Menu"
        input("Press any key to continue...")
    ```

## Implementation – Server

4. **I serverns `match`-sats, före `case _:`**, lägger vi till ett case för `("Balance", True)`. Servern hämtar saldot från dictionaryn `users`. `curUser` anger vilken användare som är inloggad.

    ```python
    case ("Balance", True):
        amount = users[curUser]["Credits"]

        response["Status"] = "success"
        response["Message"] = "Amount: " + str(amount)

        client.sendall((json.dumps(response) + "\n").encode())
    ```

    `users[curUser]` hämtar den inloggade användarens dictionary. `["Credits"]` hämtar saldot ur den dictionaryn.

## Testa
1. Logga in.
2. Välj `Balance` och kontrollera saldot.
3. Välj `Deposit` och sätt in credits.
4. Välj `Balance` igen. Saldot ska ha ökat med det insatta beloppet.
