# Guide 1 – Client, Server, Dictionary och JSON

## Målet
Koppla ihop en klient och en server. Använd dictionaries för att strukturera information och JSON för att skicka den mellan programmen.

## 1. Dictionary – key och value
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

## 2. JSON
JSON är ett textformat för strukturerad information. Python har modulen `json`:
- `json.dumps(data)` omvandlar Python-data till JSON-text.
- `json.loads(text)` omvandlar JSON-text till Python-data.

```python
import json
request = {"Action": "View Events"}
text = json.dumps(request)
requestAgain = json.loads(text)
print(requestAgain["Action"])
```

## 3. Klienten
Skapa `client.py`:

```python
import socket
import json

client = socket.socket()
client.connect(("127.0.0.1", 5000))

clientFile = client.makefile("r", encoding="utf-8")

response = json.loads(clientFile.readline())
print(response["Message"])
input("Press any key to continue...")
client.close()
```

## 4. Servern
Skapa `server.py`:

```python
import socket
import json

server = socket.socket()
server.bind(("127.0.0.1", 5000))
server.listen()

print("Server waiting for a client...")
client, address = server.accept()

clientFile = client.makefile("r", encoding="utf-8")

respons = {}
respons["Status"] = "success"
respons["Message"] = "Connected to server!

client.sendall(json.dumps(response) + "\n"))

print("Client connected:", address)
client.close()
server.close()
```

## 5. Testa
1. Starta servern.
2. Starta klienten.
3. Kontrollera att klienten skriver ut `Connected to server!`.

## TCP och meddelandegränser
Ett vanligt `recv()` garanterar inte att hela meddelandet kommer på en gång. För robust hantering används här `\n` som markerar slutet på varje JSON-meddelande i `sendall`. För att ta emot en rad åt gången används `clientFile = client.makefile("r", encoding="utf-8")` och  sedan `clientFile.readline()` när `json.loads()` anropas. Detta gör att hela meddelandet tas emot fram tills `\n` och sedan omvandlas till en dictionary med `json.loads()`.
