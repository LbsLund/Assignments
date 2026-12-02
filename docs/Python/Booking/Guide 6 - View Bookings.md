# Guide 6 – View Bookings

## Målet
Visa användarens bokningar. Vi filtrerar bokningsdictionaryn med en dictionary comprehension och använder `sum()` för att summera biljettantal.

## 1. Exempel på bookings
```python
bookings = {
    ("Alex", "Event1"): [2, 3],
    ("Sam", "Event1"): [1],
    ("Alex", "Event2"): [2]
}
```
Key är tuple `(name, event)`. Value är en lista med biljettantal från olika bokningstillfällen.

## 2. Filtrera på servern
```python
name = request["Name"]

userBookings = {
    event: tickets
    for (user, event), tickets in bookings.items()
    if user == name
}
```
Detta är en dictionary comprehension. Den går igenom alla poster i `bookings` och skapar en ny dictionary av de poster där användarnamnet i tuplen matchar `name`.

För Alex blir resultatet:
```python
{
    "Event1": [2, 3],
    "Event2": [2]
}
```

Serverns case:
```python
case ("View Bookings", True):
    name = request["Name"]
    userBookings = {
        event: tickets
        for (user, event), tickets in bookings.items()
        if user == name
    }
    response["Status"] = "success"
    response["Message"] = userBookings
    client.sendall((json.dumps(response) + "\n").encode())
```

## 3. Klienten använder sum()
```python
case "View Bookings":
    os.system("cls")
    print(menu + "\n")

    request = {"Action": menu}
    request["Name"] = input("Name: ")
    client.sendall((json.dumps(request) + "\n").encode())
    response = json.loads(client.recv(4096))

    if response["Message"]:
        for event, tickets in response["Message"].items():
            print("Event:", event, "Tickets booked:", sum(tickets))
    else:
        print("No bookings found.")

    menu = "Main Menu"
    input("Press any key to continue...")
```

`sum([2, 3])` ger `5`. Därför kan klienten visa totalsumman även om användaren gjort flera separata bokningar.

## Säkerhetsförbättring
I exempelkoden frågar klienten efter ett namn. Då kan en användare försöka visa någon annans bokningar. När inloggningen finns bör servern i stället använda `name = curUser`. Servern ska avgöra vilken användare som är inloggad.
