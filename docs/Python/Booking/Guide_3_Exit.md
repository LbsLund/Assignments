# Guide 3 – Exit

## Översikt
I den här guiden lägger vi till Exit på klient och server. Servern ska kunna vänta på klienter och hantera flera requests från samma klient.

### Två loopar på servern
- `serverActive` är den yttre loopen. Den håller servern igång och ser till att servern kan vänta på nästa klient efter att en klient kopplat från.
- `clientActive` är den inre request-loopen. Den hanterar flera förfrågningar från den aktuella klienten och avslutas när klienten väljer Exit.

Servern kan endast hanterar en klient i taget. Först när en klient kopplat från kan nästa klient ansluta.

## Implementation - Klient

1. Lägg till `case "Exit":` i klientens `match menu`, ovanför `case _:`:

    ```python
    case "Exit":
    ```
2. I `case`-blocket rensar vi konsollen med `os.system('cls')`. Sedan skickar vi en request till servern med action `"Exit"`. Vi omvandlar dictionaryn till JSON-text med `json.dumps()` och skickar den till servern med `client.sendall()`. Lägg till `\n` i slutet av texten för att markera slutet på meddelandet. Texten görs om till bytes med `.encode()` innan den skickas.

    ```python
    os.system("cls")

    request = {"Action": menu}
    client.sendall((json.dumps(request) + "\n").encode())
    ```
3. Ta emot ett svar från servern och omvandlar JSON-texten till en dictionary med `json.loads()`. Här använder vi `clientFile.readline()` för att läsa en rad i taget. Sedan skriver vi ut meddelandet från servern.

    ```python
    response = json.loads(clientFile.readline())
    print(response["Message"])
    ```
4. Vi avslutar klienten genom att sätta `menu` till en tom sträng. Då avslutas meny-loopen och klienten stängs.

    ```python
    menu = ""
    client.close()
    ```

## Implementation - Server
1. Skapa en bool och en loop som gör att servern kan ta emot flera anslutningar efter varandar. Loopen ska vara efter att socketen har satts i lyssningsläge och innan servern skriver ut att den väntar på klienter. All kod under while-loopen ska indenteras så att den tillhör loopen, förutom sista raden som stänger servern:

    ```python
    serverActive = True
    while serverActive:
    ```
2. Skapa en ytterligare en bool och en loop som gör att servern kan ta emot flera request efter varandar. Loopen ska vara inuti *serverActive*-loopen, efter klienten har anslutit, innan klienten stängs.

    ```python
    clientActive = True
    while clientActive:
    ```
3. *clientActive*-loopen ska hantera requests från klienten. Det första som ska hända i loopen är att servern tar emot JSON-text från klienten och gör om den till en Python-dictionary med `json.loads()`. 

    ```python
    request = json.loads(clientFile.readline())
    ```

4. Därefter gör servern en `match`-sats baserat på `request["Action"]`. Match-satsen ska välja vilken kod som körs baserat på vilken action klienten skickat. 

    ```python
    match (request["Action"]):
    ```

5. Match-satsen ska kunna hantera olika fall, baserat på vilken action klienten skickar. Det gör vi med hjälp av `case`-satser. För varje `case`definierar vi vilken action som ska hanteras. Om klienten skickar `"Action": "Exit"` ska servern köra koden som gör att klientens anslutning stängs och att `clientActive`-loopen avslutas. Varje `case` behöver indenteras ett steg för att tillhöra `match`-satsen.

    ```python
        case ("Exit"):

            response["Status"] = "success"
            response["Message"] = "Disconnected from server"

            client.sendall((json.dumps(response) + "\n").encode())
            client.close()
            clientActive = False
    ```

6. Om klienten skickar en action som inte finns i `match`-satsen ska servern skicka ett med ett felmeddelande till klienten. Detta gör vi med hjälp av ett default-case som hanterar alla andra actions. Det default-case ska ligga sist i match-satsen och definieras med `case _:`. 

    ```python
        case _:

            response["Status"] = "fail"
            response["Message"] = "Invalid request"

            client.sendall((json.dumps(response) + "\n").encode())
    ```

## 3. Testa
Starta servern och klienten. Välj Exit i klienten. Servern ska skriva ut att klienten har kopplat från och vänta på nästa klient. Starta en ny klient och välj Exit. Servern ska skriva ut att klienten har kopplat från och vänta på nästa klient.

