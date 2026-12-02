# 3. Exit

## Målet

När användaren väljer Exit ska klienten skicka kommandot till servern. Servern svarar och anslutningen stängs.

## Client

Lägg till ett case:

```python
case "Exit":

    os.system('cls')
    client.sendall(menu.encode())

    respons = client.recv(4096).decode()
    print(respons)

    client.close()
    menu = ""
```

Variabeln `menu` innehåller nu texten `Exit`, så den kan skickas till servern.

## Server

Servern behöver ta emot kommandot och hantera det:

```python
loggedIn = False

clientActive = True
while clientActive:

    request = client.recv(4096).decode()

    match (request, loggedIn):

        case ("Exit", True|False):

            client.sendall("Disconnected from server".encode())
            print("Client disconnected from server")

            client.close()
            clientActive = False

        case _:
            
            client.sendall("error".encode())
            print("Invalid Request:", request, "Logged in:", loggedIn)
```

Detta är en förenklad variant. I nästa steg utökas serverns match så att den också kontrollerar inloggningsstatus.

## Avsluta båda sidor

Klienten skickar Exit, servern svarar, servern stänger sin socket och klienten tar emot svaret och stänger sin socket.

## Matcha två värden

`match (request, loggedIn)` matchar en tuple med två värden. Servern tar hänsyn både till kommandot och om användaren är inloggad.

| request | loggedIn | Vad händer? |
|---|---|---|
| `Log in` | `False` | Fråga efter lösenord |
| `Log in` | `True` | Matchar inte inloggningsfallet |
| `Exit` | `False` | Avsluta anslutningen |
| `Exit` | `True` | Avsluta anslutningen |
| Annat | Valfritt | `case _` hanterar det |

## Vad betyder `True | False`?

```python
case ("Exit", True | False):
```

`True | False` betyder att värdet får vara antingen True eller False. Det är ett OR-mönster. Exit kan därför hanteras oavsett om användaren är inloggad.

## Varför är match användbart på servern?

Servern måste tolka kommandon och kontrollera om användaren får utföra dem. Klienten kan visa menyer, men servern ska alltid kontrollera behörighet.

## Testa

1. Starta `server.py`.
2. Starta `client.py` i ett annat terminalfönster.
3. Klienten visat *Start Menu* med valen: *Log in* och *Exit*.
4. När användaren väljer *Exit* så stängs kopplingen mellan klient och server.
