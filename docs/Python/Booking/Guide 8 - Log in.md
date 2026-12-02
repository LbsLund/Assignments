# Guide 8 – Log in

## Målet
Lägg till inloggning. Klientens case samlar in uppgifter och skickar en request. Servern kontrollerar användarnamn och lösenord.

## 1. Klientens Log in-case
```python
case "Log in":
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

## 2. Serverns Log in-case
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
            print(user, "successfully logged in to server!")
        else:
            response["Status"] = "fail"
            response["Message"] = "Failed to login, incorrect password!"
    else:
        response["Status"] = "fail"
        response["Message"] = "Failed to login, incorrect username!"

    client.sendall((json.dumps(response) + "\n").encode())
```

## 3. Varför ser casen olika ut?
Klientens case hanterar användargränssnittet: fråga efter uppgifter, skicka request, ta emot response och välja meny.

Serverns case hanterar reglerna: kontrollera att användaren finns, jämföra lösenord, sätta `loggedIn` och spara användaren i `curUser`.

Båda använder samma Action-värde, men klienten och servern har olika ansvar. Servern avgör om inloggningen lyckas.

## Testa
Skapa ett konto, starta om klienten och logga in. Testa också fel lösenord och ett användarnamn som inte finns.

Användare finns bara kvar så länge serverprogrammet körs. De sparas ännu inte permanent.
