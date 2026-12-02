# Guide 7 – Start Menu och Create User

## Målet
Inför Start Menu och Create User. Servern skiljer mellan requests från inloggade och utloggade klienter med en tuple i `match`.

## 1. Users-dictionary
Lägg till på servern:

```python
users = {}
```

När ett konto skapas sparas användarnamnet som key och en dictionary som value:

```python
users["Alex"] = {"Password": "abc123", "Credits": 0}
```

## 2. Klientens Start Menu
Ändra startvärdet till `menu = "Start Menu"` och lägg till:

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

## 3. Klientens Create User
```python
case "Create User":
    os.system("cls")
    print(menu + "\n")

    request = {}
    request["Action"] = menu
    request["User"] = input("User: ")
    request["Password"] = input("Password: ")

    client.sendall((json.dumps(request) + "\n").encode())
    response = json.loads(client.recv(4096))

    if response["Status"] == "success":
        menu = "Main Menu"
    else:
        menu = "Start Menu"

    print(response["Message"])
    input("Press any key to continue...")
```

## 4. Tuple i serverns match
Servern behöver kontrollera både handlingen och inloggningsstatusen:

```python
match (request["Action"], loggedIn):
    case ("Create User", False):
        ...
```

`("Create User", False)` betyder att klienten begär Create User och inte är inloggad. Tuplen innehåller två värden som matchas i samma case.

## 5. Serverns Create User
```python
loggedIn = False
curUser = ""
```

```python
case ("Create User", False):
    user = request["User"]
    password = request["Password"]

    if len(user) in range(3, 20) and user.isalnum() and user not in users:
        if len(password) in range(3, 21):
            users[user] = {"Password": password, "Credits": 0}
            loggedIn = True
            curUser = user
            response["Status"] = "success"
            response["Message"] = "Successfully created user!"
            print("Created user:", user)
        else:
            response["Status"] = "fail"
            response["Message"] = "Failed to create user, invalid password!"
    else:
        response["Status"] = "fail"
        response["Message"] = "Failed to create user, invalid username!"

    client.sendall((json.dumps(response) + "\n").encode())
```

Efter att kontot skapats loggas användaren in direkt. `loggedIn` blir True och `curUser` sparar användarnamnet.

## Testa
Prova ett giltigt namn, ett namn som redan finns och ett för kort lösenord.

**Obs:** Lösenorden lagras i klartext. Det här är endast en förenklad skolövning, inte säker lösenordshantering.
