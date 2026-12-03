# Guide 3 – Exit

## Målet
Lägg till Exit på klient och server. Servern ska kunna vänta på klienter och hantera flera requests från samma klient.

## 1. Två loopar på servern
- `serverActive` är den yttre loopen. Den håller servern igång och ser till att servern kan vänta på nästa klient efter att en klient kopplat från.
- `clientActive` är den inre request-loopen. Den hanterar flera förfrågningar från den aktuella klienten och avslutas när klienten väljer Exit.

Servern endast hanterar en klient i taget. Först när en klient kopplat från kan nästa klient ansluta.

## 2. Klientens Exit-case
Lägg till i klientens `match menu`:

```python
case "Exit":
    os.system("cls")
    request = {"Action": menu}
    client.sendall((json.dumps(request) + "\n").encode())
    response = json.loads(clientFile.readline())
    print(response["Message"])
    menu = ""
    client.close()
```

## 3. Serverns loopar
Efter att socketen har skapats, bundits och satts i lyssningsläge:

```python
serverActive = True
while serverActive:
    
    print("Server waiting for a client...")
    client, address = server.accept()

    clientFile = client.makefile("r", encoding="utf-8")

    response = {}
    respons["Status"] = "success"
    respons["Message"] = "Connected to server!"

    client.sendall((json.dumps(response) + "\n").encode())

    print("Client connected:", address)

    clientActive = True
    while clientActive:

        request = json.loads(clientFile.readline())

        match (request["Action"]):

            case ("Exit"):

                respons["Status"] = "success"
                respons["Message"] = "Disconnected from server"

                client.sendall((json.dumps(response) + "\n").encode())
                client.close()
                clientActive = False

            case _:

                response = {
                    "Status": "fail",
                    "Message": "Invalid request"
                }
                client.sendall((json.dumps(response) + "\n").encode())
```

## 4. Förstå request-loopen
Varje varv tar servern emot data, gör om JSON-texten till en Python-dictionary med `json.loads()`, läser `request["Action"]`, väljer case och skickar ett JSON-svar. `request` är alltså en dictionary som klienten har skickat.

När Exit hanteras sätts `clientActive = False`. Då lämnar servern den inre loopen och går tillbaka till `serverActive` och väntar på en ny klient.

