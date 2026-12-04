# Guide 7 – Start Menu och Create User

## Översikt
I den här guiden lägger vi till en startmeny där användaren kan skapa ett konto eller logga in. Servern sparar användare i en dictionary och håller reda på om klienten är inloggad.

### Users-dictionary
Vi använder användarnamnet som key och en dictionary med kontoinformation som value. Här sparas lösenord och antal credits.

```python
users = {
    "Alex": {
        "Password": "abc123",
        "Credits": 0
    }
}
```

## Implementation – Server

1. **I `server.py`, direkt efter imports och innan serverns socket skapas**, skapar vi en tom dictionary för användarna. Den ska ligga utanför looparna så att användarna finns kvar medan serverprogrammet körs.

    ```python
    users = {}
    ```

2. **I serverns klientdel, direkt efter att en klient har anslutit och innan `clientActive`-loopen startar**, skapar vi två variabler. `loggedIn` håller reda på om klienten är inloggad. `curUser` sparar användarnamnet för den inloggade användaren.

    ```python
    loggedIn = False
    curUser = ""
    ```

3. **I serverns `match`-sats, där vi tidigare matchade enbart `request["Action"]`**, ändrar vi uttrycket så att både action och inloggningsstatus matchas. Det är en tuple med två värden. På så sätt kan servern skilja mellan requests från inloggade och utloggade klienter.

    ```python
    match (request["Action"], loggedIn):
    ```

4. **I serverns `match`-sats, före `case _:`**, lägger vi till ett case för att skapa användare. `("Create User", False)` betyder att klienten begär att skapa ett konto och inte är inloggad.

    ```python
    case ("Create User", False):
        user = request["User"]
        password = request["Password"]
    ```

5. **I samma `case ("Create User", False)`-block, efter att användarnamn och lösenord hämtats**, kontrollerar vi att användarnamnet är 3–19 tecken långt, bara innehåller bokstäver och siffror och inte redan finns. Därefter kontrollerar vi att lösenordet är 3–20 tecken långt.

    ```python
        if len(user) in range(3, 20) and user.isalnum() and user not in users:
            if len(password) in range(3, 21):
                users[user] = {"Password": password, "Credits": 0}
                loggedIn = True
                curUser = user
                response["Status"] = "success"
                response["Message"] = "Successfully created user!"
            else:
                response["Status"] = "fail"
                response["Message"] = "Failed to create user, invalid password!"
        else:
            response["Status"] = "fail"
            response["Message"] = "Failed to create user, invalid username!"

        client.sendall((json.dumps(response) + "\n").encode())
    ```

    När kontot har skapats sparar vi användarnamnet i `curUser` och sätter `loggedIn` till `True`. Användaren loggas alltså in direkt efter att kontot skapats.

## Implementation – Klient

6. **I klienten, där variabeln `menu` får sitt startvärde efter anslutningen till servern**, ändrar vi värdet till `"Start Menu"`. Då visas startmenyn först.

    ```python
    menu = "Start Menu"
    ```

7. **I klientens `match menu`, före `case "Main Menu":` eller på motsvarande plats bland meny-casen**, lägger vi till ett case för `"Start Menu"`. Listan innehåller de tre valen. For-loopen skriver ut alternativen med nummer. Efter användarens val sparas det valda menyvalet i `menu`.

    ```python
    case "Start Menu":
        os.system("cls")
        print(menu + "\n")

        menuOptions = ["Create User", "Log in", "Exit"]

        for x in range(len(menuOptions)):
            print(x + 1, menuOptions[x])

        selected = int(input("Select option: ")) - 1
        menu = menuOptions[selected]
    ```

8. **I klientens `match menu`, före `case _:`**, lägger vi till ett case för `"Create User"`. Vi samlar in användarnamn och lösenord i en request-dictionary och skickar den till servern som JSON-text.

    ```python
    case "Create User":
        os.system("cls")
        print(menu + "\n")

        request = {}
        request["Action"] = menu
        request["User"] = input("User: ")
        request["Password"] = input("Password: ")

        client.sendall((json.dumps(request) + "\n").encode())
    ```

9. **I samma `case "Create User"`-block, direkt efter `sendall()`**, tar vi emot serverns svar med `clientFile.readline()` och omvandlar JSON-texten till en dictionary. Om status är `"success"` går klienten vidare till huvudmenyn. Annars återgår den till startmenyn.

    ```python
        response = json.loads(clientFile.readline())

        if response["Status"] == "success":
            menu = "Main Menu"
        else:
            menu = "Start Menu"

        print(response["Message"])
        input("Press any key to continue...")
    ```

## Testa
1. Starta servern och klienten.
2. Välj `Create User` och skapa ett konto med ett giltigt användarnamn och lösenord.
3. Kontrollera att klienten går vidare till `Main Menu`.
4. Avsluta klienten och starta den igen. Testa att skapa samma användarnamn en gång till. Servern ska neka det.

**Obs:** Lösenorden lagras i klartext och användarna sparas bara i serverns minne. Det här är en förenklad skolövning, inte säker lösenordshantering eller permanent lagring.
