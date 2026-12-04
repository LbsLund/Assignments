# Guide 8 – Log in

## Översikt
I den här guiden lägger vi till inloggning. Klienten skickar användarnamn och lösenord till servern. Servern kontrollerar uppgifterna och avgör om användaren får logga in.

## Implementation – Klient

1. **I klientens `match menu`, före `case _:`**, lägger vi till ett case för `"Log in"`. Vi skapar en request-dictionary och fyller den med action, användarnamn och lösenord. Sedan skickar vi requesten som JSON-text.

    ```python
    case "Log in":
        os.system("cls")
        print(menu + "\n")

        request = {}
        request["Action"] = menu
        request["User"] = input("User: ")
        request["Password"] = input("Password: ")

        client.sendall((json.dumps(request) + "\n").encode())
    ```

2. **I samma `case "Log in"`-block, direkt efter `sendall()`**, tar vi emot svaret från servern. `clientFile.readline()` läser en rad och `json.loads()` gör om JSON-texten till en dictionary. Om inloggningen lyckas går klienten till huvudmenyn, annars tillbaka till startmenyn.

    ```python
        response = json.loads(clientFile.readline())

        if response["Status"] == "success":
            menu = "Main Menu"
        else:
            menu = "Start Menu"

        print(response["Message"])
        input("Press any key to continue...")
    ```

## Implementation – Server

3. **I serverns `match`-sats, före `case _:`**, lägger vi till ett case för `("Log in", False)`. Servern hämtar användarnamn och lösenord från request-dictionaryn. Först kontrolleras om användarnamnet finns i `users`.

    ```python
    case ("Log in", False):
        user = request["User"]
        password = request["Password"]

        if user in users:
            if users[user]["Password"] == password:
                loggedIn = True
                curUser = user
                response["Status"] = "success"
                response["Message"] = "Successfully logged in to server!"
            else:
                response["Status"] = "fail"
                response["Message"] = "Failed to login, incorrect password!"
        else:
            response["Status"] = "fail"
            response["Message"] = "Failed to login, incorrect username!"

        client.sendall((json.dumps(response) + "\n").encode())
    ```

    Om användarnamnet finns jämför servern lösenordet med det sparade lösenordet. Först när båda uppgifterna stämmer sätts `loggedIn` till `True` och användarnamnet sparas i `curUser`.

## Varför ser casen olika ut?
Klientens case hanterar användargränssnittet: fråga efter uppgifter, skicka request, ta emot response och välja meny.

Serverns case hanterar reglerna: kontrollera att användaren finns, jämföra lösenord, sätta `loggedIn` och spara användaren i `curUser`.

Båda använder samma action, `"Log in"`, men klienten och servern har olika ansvar. Servern avgör om inloggningen lyckas.

## Testa
1. Skapa ett konto.
2. Avsluta klienten och starta den igen medan servern fortfarande kör.
3. Välj `Log in` och ange rätt uppgifter.
4. Testa också fel lösenord och ett användarnamn som inte finns.

Användarna finns bara kvar så länge serverprogrammet körs. De sparas ännu inte permanent.
