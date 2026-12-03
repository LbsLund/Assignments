# Guide 5 – Book Event

## Målet
Skapa en bokningsdictionary på servern. En bokning kopplas till ett namn och ett event. Vi använder en tuple som key och en lista som value.

## 1. Bokningsdictionary
Lägg till en dictionary för bokningar på servern, efter era imports innan er server-socket:

```python
bookings = {}
```

En nyckel kan vara en tuple, exempelvis `("Alex", "Event1")`. En tuple kan användas som dictionary-nyckel eftersom den är oföränderlig (immutable). En lista kan inte användas som dictionary-nyckel.

## 2. Serverns Book Event-case
```python
case "Book Event":
    event = request["Event"]
    tickets = int(request["Tickets"])
    name = request["Name"]

    if event in events:
        if tickets > 0 and tickets <= events[event]["Tickets"]:
            events[event]["Tickets"] -= tickets

            if (name, event) not in bookings:
                bookings[(name, event)] = []

            bookings[(name, event)].append(tickets)
            response["Status"] = "success"
            response["Message"] = (
                "Successfully booked " + str(tickets) +
                " tickets for " + event
            )
        else:
            response["Status"] = "fail"
            response["Message"] = "Invalid number of tickets!"
    else:
        response["Status"] = "fail"
        response["Message"] = "Event does not exist!"

    client.sendall((json.dumps(response) + "\n").encode())
```

Listan gör att flera bokningstillfällen för samma namn och event kan sparas separat. Exempelvis betyder `[2, 3]` att två biljetter bokades vid ett tillfälle och tre vid ett annat.

## 3. Klientens Book Event-case
```python
case "Book Event":
    os.system("cls")
    print(menu + "\n")

    request = {}
    request["Action"] = menu
    request["Event"] = input("Event: ")
    request["Tickets"] = input("Number of tickets: ")
    request["Name"] = input("Name: ")

    client.sendall((json.dumps(request) + "\n").encode())
    response = json.loads(clientFile.readline())

    print(response["Message"])
    menu = "Main Menu"
    input("Press any key to continue...")
```

Klienten skickar all information i en enda dictionary. Servern gör om biljettantalet till ett heltal med `int()`.

## Testa
Boka två biljetter till Event1 och visa eventen igen. Antalet lediga biljetter ska ha minskat från 20 till 18.

**Säkerhetsnotering:** I exempelkoden skickar klienten `Name`. I en riktig tjänst ska servern använda den inloggade användaren (`curUser`) i stället för att lita på ett namn som klienten skickar.
