# Guide 5 – Book Event

## Översikt
I den här guiden lägger vi till möjligheten att boka biljetter till ett event. Servern kontrollerar att eventet finns och att det finns tillräckligt många biljetter kvar. Bokningarna sparas i en dictionary.

### Tuple som dictionary-key
En tuple kan användas som key i en dictionary eftersom den är oföränderlig (*immutable*). Vi använder en tuple med namn och event som key. Värdet är en lista med biljettantal från olika bokningstillfällen.

```python
bookings = {
    ("Alex", "Event1"): [2, 3],
    ("Sam", "Event1"): [1]
}
```

## Implementation – Server

1. **I `server.py`, direkt efter `users` och innan serverns socket skapas**, skapar vi en tom dictionary för bokningarna. Den ska finnas utanför klientloopen så att bokningarna finns kvar när en klient kopplar från.

    ```python
    bookings = {}
    ```

2. **I serverns `match`-sats, före `case _:`**, lägger vi till ett case för `"Book Event"`. Vi hämtar informationen från request-dictionaryn. `int()` omvandlar biljettantalet från en sträng till ett heltal.

    ```python
    case ("Book Event", True):
        event = request["Event"]
        tickets = int(request["Tickets"])
        name = request["Name"]
    ```

3. **I samma `case ("Book Event", True)`-block, direkt efter att informationen hämtats**, kontrollerar vi först om eventet finns i `events`. Därefter kontrollerar vi att biljettantalet är större än noll och inte överstiger antalet lediga biljetter.

    ```python
        if event in events:
            if tickets > 0 and tickets <= events[event]["Tickets"]:
                events[event]["Tickets"] -= tickets
    ```

4. **I det inre `if`-blocket, efter att antalet lediga biljetter har minskats**, kontrollerar vi om bokningsnyckeln redan finns. Om den inte finns skapar vi en tom lista. Sedan lägger vi till biljettantalet i listan.

    ```python
                if (name, event) not in bookings:
                    bookings[(name, event)] = []

                bookings[(name, event)].append(tickets)
    ```

5. **I samma server-case, efter bokningen och i respektive `else`-block**, anger vi om bokningen lyckades eller misslyckades. Efter kontrollerna skickar servern svaret till klienten.

    ```python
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

## Implementation – Klient

6. **I klientens `Main Menu`-case, där `menuOptions` skapas**, lägger vi till `"Book Event"` om alternativet inte redan finns.

    ```python
    menuOptions = [
        "View Events",
        "Book Event",
        "Exit"
    ]
    ```

7. **I klientens `match menu`, före `case _:`**, lägger vi till ett case för `"Book Event"`. Vi skapar en request-dictionary och fyller den med action, event, antal biljetter och namn. `input()` returnerar strängar, så servern omvandlar biljettantalet till ett heltal.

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
    ```

8. **I samma `case "Book Event"`-block, direkt efter `sendall()`**, tar vi emot serverns svar med `clientFile.readline()` och omvandlar JSON-texten till en dictionary. Sedan skriver vi ut serverns meddelande och återgår till huvudmenyn.

    ```python
        response = json.loads(clientFile.readline())
        print(response["Message"])

        menu = "Main Menu"
        input("Press any key to continue...")
    ```

## Testa
1. Välj `Book Event`.
2. Skriv `Event1`, boka exempelvis 2 biljetter och ange ett namn.
3. Välj `View Events`. Antalet lediga biljetter för `Event1` ska nu vara 18.
4. Testa även att boka ett event som inte finns och att boka fler biljetter än vad som finns kvar.

**Säkerhetsnotering:** I den här övningen skickar klienten ett namn. I en riktig tjänst ska servern använda den inloggade användaren (`curUser`) i stället för att lita på ett namn som klienten själv skickar.
