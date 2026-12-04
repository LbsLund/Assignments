# Guide 1 – Client & Server

## Översikt
I den här guiden kopplar vi ihop en klient och en server. Vi använder dictionaries för att strukturera information och JSON för att skicka den mellan programmen.

### Dictionary – key och value
En dictionary består av nycklar (`key`) och värden (`value`). Nyckeln används för att hitta rätt värde.

```python
user = {"Username": "Alex", "Credits": 100}
print(user["Username"])
print(user["Credits"])
```

En dictionary kan innehålla en annan dictionary. I exemplet nedan innehåller `events` en dictionary med information om ett event. `Event1` är nyckeln och värdet är en dictionary med information om eventet. I dictionaryn med information om eventet finns nycklarna `Tickets`, `Location`, `Date` och `Time`. Värdena är informationen om eventet. För att hitta antalet biljetter för *Event1* används nyckeln `Tickets` i dictionaryn med information om eventet.

```python
events = {
    "Event1": {
        "Tickets": 20,
        "Location": "Location1",
        "Date": "Today",
        "Time": "18:00"
    }
}
print(events["Event1"]["Tickets"])
```

### JSON
JSON är ett textformat för strukturerad information. Python har modulen `json`:
- `json.dumps(data)` omvandlar Python-data till JSON-text.
- `json.loads(text)` omvandlar JSON-text till Python-data.

Ett vanligt `recv()` garanterar inte att hela meddelandet kommer på en gång. För robust hantering används här `\n` som markerar slutet på varje meddelande i `sendall`. För att ta emot en rad åt gången används `clientFile = client.makefile("r", encoding="utf-8")` och  sedan `clientFile.readline()` när `json.loads()` anropas. Detta gör att hela meddelandet tas emot fram tills `\n` och sedan omvandlas till en dictionary med `json.loads()

```python
import json
request = {"Action": "View Events"}
text = json.dumps(request)
requestAgain = json.loads(text)
print(requestAgain["Action"])
```

## Implementation - Klient
1. Skapa `client.py`.

2. Överst i klienten importerar vi modulerna `socket` och `json`. 

    ```python
    import socket
    import json
    ```

3. Efter imports skapar en vi en socket och anslut till servern med samma IP-adress och port som servern med hjälp av `socket.connect()`, skicka in en tuple med IP-adress och port.

    ```python
    client = socket.socket()
    client.connect(("127.0.0.1", 5000))
    ```

4. Efter att klienten anslutit till servern skapar vi ett fil-objekt med `client.makefile()`.Vi skickar in  "r" som står för *read* och gör så att det går att läsa från objektet. För att omvandla data mellan bytes och strängar skickar vi in `encoding="utf-8"`. 

    ```python
    clientFile = client.makefile("r", encoding="utf-8")
    ```

5. Efter att ha skapat fil-objektet tar vi emot ett svar från servern och omvandlar JSON-texten till en dictionary med `json.loads()`. Här använder vi `clientFile.readline()` för att läsa en rad i taget. Sedan skriver vi ut meddelandet från servern och väntar på input från användaren.

    ```python
    response = json.loads(clientFile.readline())
    print(response["Message"])
    input("Press any key to continue...")
    ```

6. Efter att vi tagit emot input från användaren avslutar vi med att stänga anslutningen till servern.

    ```python
    client.close()
    ```

## Implementation - Server
1. Skapa `server.py`.

2. Överst i servern importerar vi modulerna `socket` och `json`. 

    ```python
    import socket
    import json
    ```

3. Efter imports skapar vi en socket, binder den till en IP-adress och port, och sätt den i lyssningsläge. Viktigt att IP-adressen och porten är samma som klienten ansluter till.

    ```python
    server = socket.socket()
    server.bind(("127.0.0.1", 5000))
    server.listen()
    ```

4. Efter att vi satt servern i lyssningsläge skriver vi ut att servern väntar på en klient. Använd `server.accept()` för att ta emot en anslutning från klienten. `server.accept()` returnerar en *client-socket* och adressen till klienten. Skriv ut att klienten har anslutit till servern.

    ```python
    print("Server waiting for a client...")
    client, address = server.accept()
    print("Client connected:", address)
    ```

5. Efter att klienten anslutit skapar vi ett fil-objekt med `client.makefile()` på samma sätt som i klienten.

    ```python
    clientFile = client.makefile("r", encoding="utf-8")
    ```

6. Efter att ha skapat fil-objektet skapar vi en dictionary med ett meddelande som skickas till klienten. Använd keyn "Status" för att ange om anslutningen lyckades och "Message" för information som klienten behöver.

    ```python
    response = {}
    response["Status"] = "success"
    response["Message"] = "Connected to server!"
    ```

7. Efter att dictionaryn skapats omvandlar vi den till JSON-text med `json.dumps()` och skickar den till klienten med `client.sendall()`. Lägg till `\n` för att markera slutet på meddelandet. Texten görs om till bytes med `.encode()` innan den skickas.

    ```python
    client.sendall((json.dumps(response) + "\n").encode())
    ```

8. Efter att ha skickat meddelandet stänger vi anslutningen till klienten och servern.

    ```python
    client.close()
    server.close()
    ```

## 3. Testa
1. Starta servern.
2. Starta klienten.
3. Kontrollera att klienten skriver ut `Connected to server!`.

