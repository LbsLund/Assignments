# Guide 1 – Client & Server

## Målet
Koppla ihop en klient och en server. Använd dictionaries för att strukturera information och JSON för att skicka den mellan programmen.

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



## 1. Klienten
1. Skapa `client.py`.

2. Överst i klienten importerar vi modulerna `socket` och `json`. 

    ```python
    import socket
    import json
    ```

3. Skapa en socket och ansluter till servern med med samma IP-adress och port som servern lyssnar på (se - 2. Server).

    ```python
    client = socket.socket()
    client.connect(("127.0.0.1", 5000))
    ```
4. Vi skapar ett fil-objekt med `client.makefile()`, "r" betyder *read* och gör så att det går att läsa från objektet. För att omvandla bytes till strängar använder vi `encoding="utf-8"`. 
 
    ```python
    clientFile = client.makefile("r", encoding="utf-8")
    ```

5. Vi tar emot ett svar från servern och omvandlar JSON-texten till en dictionary med `json.loads()`. Här använder vi `clientFile.readline()` för att läsa en rad i taget. Sedan skriver vi ut meddelandet från servern och väntar på input från användaren.

    ```python
    response = json.loads(clientFile.readline())
    print(response["Message"])
    input("Press any key to continue...")
    ```
6. Till avslutar vi med att stänga anslutningen till servern.

    ```python
    client.close()
    ```

## 2. Servern
1. Skapa `server.py`.

2. Överst i servern importerar vi modulerna `socket` och `json`. 

    ```python
    import socket
    import json
    ```
3. Skapa en socket, bind den till en IP-adress och port, och sätt den i lyssningsläge.

    ```python
    server = socket.socket()
    server.bind(("127.0.0.1", 5000))
    server.listen()
    ```
4. Skriv ut att servern väntar på en klient. Använd `server.accept()` för att ta emot en anslutning från klienten. `server.accept()` returnerar en *client-socket* och adressen till klienten. Skriv ut att klienten har anslutit till servern.


    ```python
    print("Server waiting for a client...")
    client, address = server.accept()
    print("Client connected:", address)
    ```
5. Skapa ett fil-objekt med `client.makefile()`, "r" betyder *read* och gör så att det går att läsa från objektet. För att omvandla bytes till strängar använder vi `encoding="utf-8"`. 

    ```python
    clientFile = client.makefile("r", encoding="utf-8")
    ```
6. Skapa en dictionary med ett meddelande som skickas till klienten. Använd keyn "Status" för att ange om anslutningen lyckades och "Message" för att skicka ett meddelande. 

    ```python
    response = {}
    response["Status"] = "success"
    response["Message"] = "Connected to server!"
    ```

7. Omvandla dictionaryn till JSON-text med `json.dumps()` och skicka den till klienten med `client.sendall()`. Lägg till `\n` i slutet av texten för att markera slutet på meddelandet. texten görs om till bytes med `.encode()` innan den skickas.

    ```python
    client.sendall((json.dumps(response) + "\n").encode())
    ```

8. Stäng anslutningen till klienten och servern.

    ```python
    client.close()
    server.close()
    ```

## 3. Testa
1. Starta servern.
2. Starta klienten.
3. Kontrollera att klienten skriver ut `Connected to server!`.

