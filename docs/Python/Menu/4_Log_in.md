# 4. Log in

## Målet

Klienten skickar Log in. Servern frågar efter lösenord och kontrollerar om det är rätt. I denna övning är lösenordet `admin`.

## Client

Lägg till detta case:

```python
case "Log in":

    os.system('cls')
    print(menu + "\n")

    client.sendall(menu.encode())
    respons = client.recv(4096).decode()
    print(respons, end=' ')

    password = input()
    client.sendall(password.encode())

    respons = client.recv(4096).decode()
    print(respons)

    if message == "success":
        menu = "Main Menu"
    else:
        menu = "Start Menu"
    
    input("Press any key to continue...")
```

## Server

Servern behöver hålla reda på inloggningsstatus:

```python
case ("Log in", False):

    client.sendall("Password:".encode())
    password = client.recv(4096).decode()

    if password == "admin":
        loggedIn = True
        client.sendall("success".encode())
        print(address, " successfully logged in to server")
    else:
        client.sendall("fail".encode())
        print(address, " failed to logged in to server")
```

## Inloggning

- `loggedIn` finns på servern; klienten kan inte själv bestämma att den är inloggad.
- Lösenordet `admin` är bara ett undervisningsexempel, inte säker lösenordshantering.

## Testa

1. Starta `server.py`.
2. Starta `client.py` i ett annat terminalfönster.
3. Klienten visat *Start Menu* med valen: *Log in* och *Exit*.
4. När användaren väljer *Log in* visas den menyn.
5. Om användaren anger rätt lösenord skriver klienten ut meddelandet *success*, tryck på valfri tangent för att komma vidare, inget mer händer.
6. Om användaren anger fel lösenord skriver klienten ut meddelandet: *fail*, tryck på valfri tangent för att komma vidare, *Start Menu* visas.
