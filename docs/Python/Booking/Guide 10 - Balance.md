# Guide 10 – Balance

## Målet
Visa den inloggade användarens saldo. Klienten skickar bara vilken handling som önskas. Servern vet redan vem som är inloggad.

## 1. Klientens Balance-case
```python
case "Balance":
    os.system("cls")
    print(menu + "\n")

    request = {"Action": menu}
    client.sendall((json.dumps(request) + "\n").encode())
    response = json.loads(client.recv(4096))

    print(response["Message"])
    menu = "Main Menu"
    input("Press any key to continue...")
```

## 2. Serverns Balance-case
```python
case ("Balance", True):
    amount = users[curUser]["Credits"]

    response["Status"] = "success"
    response["Message"] = "Amount: " + str(amount)

    client.sendall((json.dumps(response) + "\n").encode())
```

## 3. Förstå dictionary-uttrycket
`users[curUser]` hämtar den inloggade användarens dictionary.
`users[curUser]["Credits"]` hämtar saldot i den dictionaryn.

## Testa
Logga in, välj Balance, gör en Deposit och välj Balance igen. Saldot ska ha ökat.
