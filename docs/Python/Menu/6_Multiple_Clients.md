# 6. Flera klienter efter varandra

## Målet

Servern ska kunna ta emot flera klienter efter varandra. När en klient väljer Exit stängs den anslutningen, men servern fortsätter att vänta på nästa klient.

I det här steget hanterar servern **en klient åt gången**. Den väntar alltså med nästa klient tills den nuvarande har kopplat från.

## Server – ta emot flera klienter

Tidigare accepterade servern en enda klient:

```python
client, address = server.accept()
```

Flytta i stället anslutningshanteringen in i en yttre loop:

```python
serverActive = True

while serverActive:

    print("Server waiting for a client...")

    client, address = server.accept()
    print("Client connected: ", address)

    client.sendall("Connected to server".encode())

    clientActive = True
    while clientActive:

        service = client.recv(4096).decode()

        match service:
            case "Exit":
                client.sendall("Disconnected from server".encode())
                print("Client disconnected from server")
                client.close()
                clientActive = False

            case _:
                client.sendall("error".encode())
```

## Två loopar med olika uppgifter

- Den **yttre loopen**, `while serverActive`, väntar på nya klienter.
- `server.accept()` väntar tills en klient ansluter.
- Den **inre loopen**, `while clientActive`, hanterar den anslutna klientens meddelanden.
- När klienten skickar `Exit` stängs klientens socket och `clientActive` sätts till `False`.
- Då avslutas den inre loopen och servern går tillbaka till den yttre loopen. Nästa varv väntar servern på en ny klient.

`serverActive` är här alltid `True`. Den används för att hålla servern igång. I den här grundversionen finns ännu inget kommando för att stänga av servern på ett kontrollerat sätt.

## Viktigt: en klient åt gången

Den här lösningen hanterar inte flera anslutna klienter samtidigt. Om en klient är ansluten och inte skickar något mer kommer servern att vänta på den klienten. För att hantera flera klienter samtidigt behöver man senare exempelvis använda trådar (`threading`) eller asynkron programmering.

## Testa

1. Starta `server.py`.
2. Starta `client.py` i ett annat terminalfönster.
3. Välj Exit på klienten.
4. Kontrollera att servern skriver ut att klienten har kopplat från.
5. Starta klienten igen.
6. Kontrollera att servern accepterar den nya anslutningen.

Servern ska fortsätta vara igång mellan klienternas anslutningar.

## En viktig förbättring att känna till

Om klienten stängs oväntat kan `recv()` returnera tomma bytes (`b""`). Den här grundversionen behöver då också avsluta klientloopen. Exempelvis kan man kontrollera mottagna data innan man avkodar dem:

```python
data = client.recv(4096)

if not data:
    print("Client disconnected")
    client.close()
    clientActive = False
else:
    service = data.decode()
```

Detta är en bra vidareutveckling när grundflödet fungerar.
