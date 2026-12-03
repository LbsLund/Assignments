# Guide 4 – View Events

## Målet
Lägg till View Events. Klienten ber servern om eventen. Servern skickar `events` som JSON och klienten skriver ut informationen.

## 1. Eventdictionary på servern
Lägg till en dictionary för events på servern, efter era imports innan er server-socket:

```python
events = {
    "Event1": {"Tickets": 20, "Location": "Location1",
               "Date": "Today", "Time": "18:00"},
    "Event2": {"Tickets": 15, "Location": "Location2",
               "Date": "Today", "Time": "19:00"},
    "Event3": {"Tickets": 30, "Location": "Location3",
               "Date": "Tomorrow", "Time": "20:00"}
}
```
Eventnamnet är key. Värdet är en dictionary med eventets egenskaper.

## 2. Klientens menyval
Lägg till i klientens `match menu`:

```python
case "View Events":
    os.system("cls")
    print(menu + "\n")

    request = {"Action": menu}
    client.sendall((json.dumps(request) + "\n").encode())
    response = json.loads(clientFile.readline())

    for event, details in response["Message"].items():
        print("Event:", event)
        for key, value in details.items():
            print(key + ":", value)
        print()

    menu = "Main Menu"
    input("Press any key to continue...")
```
## 3. Serverns case
Lägg till i serverns `match`:

```python
case "View Events":
    response["Status"] = "success"
    response["Message"] = events
    client.sendall((json.dumps(response) + "\n").encode())
```

Servern skickar eventinformationen i `Message`. När klienten använder `json.loads()` blir JSON-objektet en Python-dictionary igen.

## 4. Förstå looparna
Den yttre loopen går igenom alla event. `event` blir eventnamnet och `details` blir dictionaryn med information om eventet. Den inre loopen går igenom egenskaperna i eventet, exempelvis `Tickets` och `20`.

## Testa
Välj View Events och kontrollera att alla tre event skrivs ut.

**Diskussion:** Servern skickar här hela eventdictionaryn. Om viss information inte ska visas för klienten bör servern skapa en separat dictionary med bara de fält klienten behöver.
