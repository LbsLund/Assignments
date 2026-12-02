# Guide 11 – Använd credits för att betala för ett event

## Målet
Utveckla Book Event så att användaren betalar med credits. Koden ingår inte i exempelkoden – här är det en vidareutvecklingsuppgift.

## 1. Lägg till biljettpris
Varje event kan få ett pris:

```python
events = {
    "Event1": {
        "Tickets": 20,
        "Location": "Location1",
        "Date": "Today",
        "Time": "18:00",
        "Price": 25
    }
}
```

## 2. Räkna ut kostnaden
Om användaren vill köpa tre biljetter och varje biljett kostar 25 credits:

```python
tickets = 3
price = events[event]["Price"]
totalCost = tickets * price
```

`totalCost` blir 75.

## 3. Kontroller på servern
Servern bör kontrollera:
1. Finns eventet?
2. Är biljettantalet större än noll?
3. Finns tillräckligt många biljetter kvar?
4. Har användaren tillräckligt med credits?

```python
if tickets > 0 and tickets <= events[event]["Tickets"]:
    totalCost = tickets * events[event]["Price"]

    if users[curUser]["Credits"] >= totalCost:
        # Alla kontroller är godkända – genomför köpet.
        ...
    else:
        # Användaren har för lite credits.
        ...
```

## 4. Uppdatera data vid lyckat köp
När alla kontroller är godkända kan servern uppdatera saldot, eventet och bokningsdictionaryn:

```python
users[curUser]["Credits"] -= totalCost
events[event]["Tickets"] -= tickets

if (curUser, event) not in bookings:
    bookings[(curUser, event)] = []

bookings[(curUser, event)].append(tickets)
```

Använd `curUser` i bokningsnyckeln, inte ett namn som klienten själv skickar.

## 5. Viktig ordning
Genomför inte någon ändring förrän alla kontroller är godkända. Annars kan pengar eller biljetter dras även om köpet misslyckas.

## Egen uppgift
Lägg till pris på alla event och bygg in betalningen i Book Event. Visa ett tydligt svar när köpet lyckas eller misslyckas. Testa både tillräckligt och otillräckligt saldo.
