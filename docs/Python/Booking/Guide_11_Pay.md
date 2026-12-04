# Guide 11 – Använd credits för att betala för ett event

## Översikt
I den här guiden vidareutvecklar du `Book Event` så att användaren betalar med credits när biljetter bokas. Koden ingår inte i den tidigare exempellösningen. Det är en egen vidareutvecklingsuppgift.

All kontroll och uppdatering ska göras på servern. Klienten skickar önskat event och antal biljetter, men servern kontrollerar pris, tillgänglighet och användarens saldo.

## Implementation – Server

1. **I `server.py`, i dictionaryn `events` där eventen definieras**, lägger vi till nyckeln `"Price"` för varje event. Värdet anger priset för en biljett i credits.

    ```python
    events = {
        "Event1": {
            "Tickets": 20,
            "Location": "Location1",
            "Date": "Today",
            "Time": "18:00",
            "Price": 25
        },
        "Event2": {
            "Tickets": 15,
            "Location": "Location2",
            "Date": "Today",
            "Time": "19:00",
            "Price": 40
        },
        "Event3": {
            "Tickets": 30,
            "Location": "Location3",
            "Date": "Tomorrow",
            "Time": "20:00",
            "Price": 30
        }
    }
    ```

2. **I serverns `case ("Book Event", True)`, efter att event och biljettantal hämtats från request-dictionaryn**, hämtar vi även den inloggade användarens namn från `curUser`. Använd inte ett namn som klienten själv skickar för att välja konto.

    ```python
    event = request["Event"]
    tickets = int(request["Tickets"])
    user = curUser
    ```

3. **I samma `case ("Book Event", True)`-block, där servern kontrollerar om eventet finns**, behåller vi först kontrollen av eventet. Därefter kontrollerar vi att biljettantalet är större än noll och att tillräckligt många biljetter finns kvar. Först när dessa kontroller är godkända räknar vi ut den totala kostnaden.

    ```python
    if event in events:
        if tickets > 0 and tickets <= events[event]["Tickets"]:
            price = events[event]["Price"]
            totalCost = tickets * price
    ```

4. **I det inre `if`-blocket, direkt efter att `totalCost` räknats ut**, kontrollerar vi om användaren har tillräckligt med credits. Om saldot räcker kan köpet genomföras. Annars ska bokningen avbrytas utan att saldot eller antalet lediga biljetter ändras.

    ```python
            if users[user]["Credits"] >= totalCost:
                # Köpet kan genomföras.
                pass
            else:
                response["Status"] = "fail"
                response["Message"] = "Not enough credits!"
    ```

5. **I grenen där saldot räcker, i stället för `pass`**, genomför vi köpet. Vi drar kostnaden från saldot, minskar antalet lediga biljetter och sparar bokningen. Använd `(user, event)` som dictionary-key och lägg biljettantalet i listan.

    ```python
            if users[user]["Credits"] >= totalCost:
                users[user]["Credits"] -= totalCost
                events[event]["Tickets"] -= tickets

                if (user, event) not in bookings:
                    bookings[(user, event)] = []

                bookings[(user, event)].append(tickets)

                response["Status"] = "success"
                response["Message"] = (
                    "Booked " + str(tickets) + " tickets for " + event +
                    ". Cost: " + str(totalCost) + " credits."
                )
    ```

6. **I samma `case ("Book Event", True)`-block, i de yttre `else`-grenarna**, skickar vi felmeddelanden om eventet inte finns eller om biljettantalet är ogiltigt. Efter samtliga kontroller skickar servern svaret till klienten.

    ```python
        else:
            response["Status"] = "fail"
            response["Message"] = "Invalid number of tickets!"
    else:
        response["Status"] = "fail"
        response["Message"] = "Event does not exist!"

    client.sendall((json.dumps(response) + "\n").encode())
    ```

    Kontrollera indenteringen noggrant när du kombinerar koddelarna. Den sista `sendall()` ska ligga i `case`-blocket, men utanför de inre `if`-satserna.

## Implementation – Klient

7. **I klientens `case "Book Event"`, där request-dictionaryn skapas**, behöver vi inte skicka pris eller saldo. Klienten skickar bara event och biljettantal. Servern hämtar priset från sin egen eventdictionary och saldot från användarkontot.

    ```python
    request = {}
    request["Action"] = menu
    request["Event"] = input("Event: ")
    request["Tickets"] = input("Number of tickets: ")

    client.sendall((json.dumps(request) + "\n").encode())
    ```

8. **I samma `case "Book Event"`-block, direkt efter att svaret tagits emot**, skriver vi ut serverns meddelande. Använd samma mottagning som i övriga guider.

    ```python
    response = json.loads(clientFile.readline())
    print(response["Message"])
    ```

## Testa
1. Sätt ett pris på varje event.
2. Logga in och sätt in credits med `Deposit`.
3. Boka biljetter när saldot räcker. Kontrollera både saldo och antal lediga biljetter.
4. Försök boka när saldot inte räcker. Kontrollera att varken saldo eller antal lediga biljetter ändras.
5. Försök boka fler biljetter än vad som finns kvar.

## Viktigt
Genomför inga ändringar förrän alla kontroller är godkända. Annars kan credits dras eller biljetter reserveras även om köpet misslyckas. Servern ska alltid ansvara för pris, saldo, tillgänglighet och bokningsregler.
