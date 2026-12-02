# Guide 9 – Deposit

## Målet
Låt den inloggade användaren sätta in credits. Klienten skickar beloppet och servern kontrollerar att det är större än noll.

## 1. Klientens Deposit-case
```python
case "Deposit":
    os.system("cls")
    print(menu + "\n")

    request = {}
    request["Action"] = menu
    request["Amount"] = input("Amount: ")

    client.sendall((json.dumps(request) + "\n").encode())
    response = json.loads(client.recv(4096))

    print(response["Message"])
    menu = "Main Menu"
    input("Press any key to continue...")
```
`input()` ger en sträng. Därför gör servern om beloppet till ett heltal.

## 2. Serverns Deposit-case
```python
case ("Deposit", True):
    amount = int(request["Amount"])

    if amount > 0:
        users[curUser]["Credits"] += amount
        response["Status"] = "success"
        response["Message"] = "Successfully deposited " + str(amount)
        print(curUser, "successfully deposited:", amount)
    else:
        response["Status"] = "fail"
        response["Message"] = "Failed to deposit, invalid amount: " + str(amount)
        print(curUser, "failed to deposit:", amount)

    client.sendall((json.dumps(response) + "\n").encode())
```

`curUser` pekar ut den inloggade användaren. Servern uppdaterar därför rätt konto.

## Testa
Sätt in 100, prova 0 och ett negativt tal. Kontrollera saldot med Balance i nästa guide.

**Förbättring:** `int()` ger ett fel om användaren skriver bokstäver. Lägg senare till `try`/`except` för felaktig inmatning.
