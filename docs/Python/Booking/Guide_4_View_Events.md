# Guide 4 – View Events

## Översikt
I den här guiden lägger vi till möjligheten att visa de event som finns på servern. Klienten skickar en request med action `"View Events"`. Servern skickar tillbaka eventinformationen som JSON och klienten skriver ut den.

## Implementation – Server

1. **I `server.py`, direkt efter imports och innan serverns socket skapas**, skapar vi en dictionary med de event som ska finnas. Eventnamnet används som key och värdet är en dictionary med information om eventet.

    ```python
    events = {
        "Event1": {
            "Tickets": 20,
            "Location": "Location1",
            "Date": "Today",
            "Time": "18:00"
        },
        "Event2": {
            "Tickets": 15,
            "Location": "Location2",
            "Date": "Today",
            "Time": "19:00"
        },
        "Event3": {
            "Tickets": 30,
            "Location": "Location3",
            "Date": "Tomorrow",
            "Time": "20:00"
        }
    }
    ```

2. **I serverns `match`-sats, efter övriga `case`-satser och före `case _:`**, lägger vi till ett case som hanterar `"View Events"`. `True` betyder att klienten måste vara inloggad för att få visa eventen. Vi lägger eventdictionaryn i `response["Message"]` och skickar svaret som JSON-text. `\n` markerar slutet på meddelandet.

    ```python
    case ("View Events", True):
        response["Status"] = "success"
        response["Message"] = events
        client.sendall((json.dumps(response) + "\n").encode())
    ```

## Implementation – Klient

3. **I klientens `Main Menu`-case, där listan `menuOptions` skapas**, lägger vi till `"View Events"` om alternativet inte redan finns. Det gör att användaren kan välja funktionen i huvudmenyn.

    ```python
    menuOptions = [
        "View Events",
        "Exit"
    ]
    ```

4. **I klientens `match menu`, före `case _:`**, lägger vi till ett case för `"View Events"`. Först rensar vi terminalen och skriver ut menyns namn. Sedan skapar vi en request-dictionary med action och skickar den som JSON. Vi avslutar JSON-texten med `\n` och omvandlar texten till bytes med `encode()`.

    ```python
    case "View Events":
        os.system("cls")
        print(menu + "\n")

        request = {"Action": menu}
        client.sendall((json.dumps(request) + "\n").encode())
    ```

5. **I samma `case "View Events"`-block, direkt efter `sendall()`**, tar vi emot serverns svar. `clientFile.readline()` läser en hel rad fram till `\n`. `json.loads()` omvandlar JSON-texten till en Python-dictionary igen.

    ```python
        response = json.loads(clientFile.readline())
    ```

6. **I samma `case "View Events"`-block, efter att svaret tagits emot**, går vi igenom eventdictionaryn. Den yttre loopen går igenom varje event. `event` blir eventnamnet och `details` blir dictionaryn med information om eventet. Den inre loopen skriver ut varje egenskap och dess värde.

    ```python
        for event, details in response["Message"].items():
            print("Event:", event)
            for key, value in details.items():
                print(key + ":", value)
            print()

        menu = "Main Menu"
        input("Press any key to continue...")
    ```

## Testa
1. Starta `server.py`.
2. Starta `client.py` och logga in.
3. Välj `View Events`.
4. Kontrollera att alla tre event skrivs ut med biljetter, plats, datum och tid.

**Kom ihåg:** Servern skickar informationen som JSON. När klienten använder `json.loads()` blir informationen en Python-dictionary igen.
