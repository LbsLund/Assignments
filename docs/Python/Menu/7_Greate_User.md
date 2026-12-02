# 7. Skapa användare och logga in

## Målet

Servern ska kunna skapa användarkonton och kontrollera inloggningar.

Användarna sparas i en dictionary på servern. Varje användare får ett användarnamn och ett lösenord. När användaren loggar in kontrollerar servern att uppgifterna stämmer och ändrar sedan `loggedIn` till `True`.

I den här övningen är kontona bara sparade i minnet. De finns kvar så länge serverprogrammet körs, men försvinner när servern stängs av.

## Server – lagra användare

Lägg till en dictionary före serverns loop:

```python
users = {}
```

Dictionaryn använder användarnamnet som nyckel och lösenordet som värde. Exempel:

```python
users = {
    "Alex": "abc123",
    "Sam": "qwerty"
}
```

När en användare skapas läggs ett nytt par med nyckel och värde till i dictionaryn.

## Server – skapa användare

Lägg till ett nytt fall i serverns `match`:

```python
case ("Create User", False):

    client.sendall("User name:".encode())
    user = client.recv(4096).decode().strip()

    if len(user) in range(3, 20) and user.isalnum() and user not in users:
        client.sendall("success".encode())

        client.sendall("Password:".encode())
        password = client.recv(4096).decode().strip()

        if len(password) in range(3, 20):
            users[user] = password
            client.sendall("success".encode())
            print("Created user:", user)
        else:
            client.sendall("fail".encode())
    else:
        client.sendall("fail".encode())
```

Servern kontrollerar användarnamnet:

- `len(user) in range(3, 20)` innebär att användarnamnet ska vara 3–19 tecken långt.
- `user.isalnum()` innebär att det bara får innehålla bokstäver och siffror.
- `user not in users` kontrollerar att användarnamnet inte redan finns.

Därefter kontrolleras lösenordets längd. Om det godkänns sparas användaren med `users[user] = password`.

## Client – skapa användare

Lägg till `Create User` i startmenyn:

```python
menuOptions = ["Create User", "Log in", "Exit"]
```

Lägg sedan till ett case i klientens `match`:

```python
case "Create User":

    os.system('cls')
    print(menu + "\n")

    client.sendall(menu.encode())

    respons = client.recv(4096).decode()
    print(respons, end=' ')
    user = input()
    client.sendall(user.encode())

    respons = client.recv(4096).decode()

    if respons == "success":
        respons = client.recv(4096).decode()
        print(respons, end=' ')
        password = input()

        client.sendall(password.encode())
        respons = client.recv(4096).decode()

        if respons == "success":
            print("User created!")
        else:
            print("Password not valid, try another!")
    else:
        print("Username not valid!")

    menu = "Start Menu"
    input("Press any key to continue...")
```

Klienten och servern måste skicka och ta emot meddelanden i samma ordning. Exempelvis väntar servern på användarnamnet efter att den skickat `User name:`. Klienten måste därför skicka användarnamnet innan den väntar på nästa svar.

## Server – logga in

Lägg till ett fall för inloggning:

```python
case ("Log in", False):

    client.sendall("Username:".encode())
    user = client.recv(4096).decode()

    if user in users:
        client.sendall("success".encode())

        client.sendall("Password:".encode())
        password = client.recv(4096).decode()

        if users[user] == password:
            client.sendall("success".encode())
            loggedIn = True
            print(user, "successfully logged in to server")
        else:
            client.sendall("fail".encode())
            print(user, "failed to log in to server")
    else:
        client.sendall("fail".encode())
        print(user, "failed to log in to server")
```

Servern gör två kontroller:

1. Finns användarnamnet i `users`?
2. Stämmer lösenordet med lösenordet som är sparat för användaren?

Först när båda kontrollerna lyckas sätts `loggedIn = True`.

## Client – logga in

Klienten skickar kommandot `Log in`, frågar användaren efter uppgifterna och skickar dem till servern:

```python
case "Log in":

    os.system('cls')
    print(menu + "\n")

    client.sendall(menu.encode())

    respons = client.recv(4096).decode()
    print(respons, end=' ')

    user = input()
    client.sendall(user.encode())

    respons = client.recv(4096).decode()

    if respons == "success":
        respons = client.recv(4096).decode()
        print(respons, end=' ')

        password = input()
        client.sendall(password.encode())

        respons = client.recv(4096).decode()

        if respons == "success":
            print("You successfully logged in to server!")
            menu = "Main Menu"
        else:
            print("Incorrect password!")
            menu = "Start Menu"
    else:
        print("Username not valid!")
        menu = "Start Menu"

    input("Press any key to continue...")
```

När servern bekräftar inloggningen byter klienten meny till `Main Menu`. Det är servern som har kontrollerat uppgifterna och satt `loggedIn` till `True`.

## Varför finns `loggedIn` på servern?

Klienten ansvarar för att visa menyer och läsa in användarens val. Servern ansvarar för att kontrollera vad användaren får göra.

Klienten ska alltså inte själv kunna bestämma att användaren är inloggad. Det är serverns variabel `loggedIn` som avgör om servern accepterar kommandon som kräver inloggning.

I serverns `match` används därför två värden:

```python
match (service, loggedIn):
```

Exempelvis matchar `("Log in", False)` bara när kommandot är `Log in` och användaren ännu inte är inloggad.

## Testa

1. Starta `server.py`.
2. Starta `client.py`.
3. Välj `Create User`.
4. Ange ett användarnamn med 3–19 bokstäver eller siffror.
5. Ange ett lösenord med 3–19 tecken.
6. Kontrollera att klienten meddelar att användaren har skapats.
7. Välj `Log in`.
8. Ange det nya användarnamnet och lösenordet.
9. Kontrollera att klienten meddelar att inloggningen lyckades och visar `Main Menu`.
10. Testa att logga in med fel lösenord och med ett användarnamn som inte finns.

## Begränsningar och säkerhet

Det här är en övningslösning, inte ett säkert inloggningssystem:

- Lösenorden sparas i klartext i serverns minne.
- Kontona försvinner när serverprogrammet stängs av.
- Lösenordet skickas över anslutningen utan kryptering.
- Kontrollerna av användarnamn och lösenord är förenklade.

I en riktig tjänst ska lösenord lagras med en lämplig lösenordshash och anslutningen skyddas med kryptering, exempelvis TLS.
