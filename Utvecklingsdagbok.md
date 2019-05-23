# Utvecklingsdagbok
## 2019-05-23 (sista lektionen)
### Vad jag har gjort
- Förbättrat error handling (användarvänligt error om man försöker registrera en användare som redan finns)
- Fixat ER diagram

## 2019-05-16
### Vad jag har gjort
- Gjort klart dokumentationen
- (Bytt namn på 'db.rb' till 'model.rb')
- Förbättrat user input checks så att man inte längre kan skapa användare/subs/posts/etc. utan namn/lösenord/etc.
- Dubbla lösenordsfält för registrering

### Vilka problem jag haft
Visste inte hur jag skulle kontrollera att användaren inte skapar användarnamn/subs/etc. som är tomma eller bara har mellanrum på ett bra sätt så sökte upp hur man gjorde det.

### Vad jag ska göra nästa gång
Antagligen kommer jag förbättra user input ännu mer så att man inte kan registrera en användare med samma användarnamn som en som redan existerar. Jag kommer också att fixa till ER diagrammet.

## 2019-05-09
### Vad jag har gjort
Jag har dokumenterat alla routes och en del av Model.

### Vilka problem jag haft
Tog lite tid att förstå hur man skulle dokumentera. Kollade i exemplen för att lära mig.

### Vad jag ska göra nästa gång
Vet inte vad som är planerat, men jag kommer fortsätta med dokumentationen antingen då eller hemma.

## 2019-05-02
### Vad jag har gjort
- (Hemma dagen innan fixade jag så att posts fungerade)
- Gjorde det möjligt att upvota och downvota posts (rösta)
- Alla posts syns nu också på index sidan
- Gjorde det möjligt att radera posts

### Vilka problem jag haft
Hade problem med att få in UTF-8 symboler, men efter att ha försökt i en halvtimme utan att få det att fungera valde jag att istället bara använda vanlig text.

### Vad jag ska göra nästa gång
Finns ingen nästa gång förutom komplettering, men jag ska finslipa hemsidan (bl.a. fixa redigering av posts) och skapa ER-diagram hemma.

## 2019-04-25
### Vad jag har gjort
- Beskrivit en del av arkitekturen
- Lagt till bios/about-me:s till varje användares sida som kan redigeras
- Lagt till info om varje sub som kan redigeras
- Sida för att skapa nya posts
- Förberett för systemet för postning
- Ändrad layout när man är inloggad:
  - Istället för register & login länkar visas länkar till ens profil och en logga ut knapp i den högra navbaren
- Utloggning
- (CSS)

### Vilka problem jag haft
Hade problem med CSS:n för grid:en på subs, men kunde inte snabbt komma på hur jag skulle fixa det så jag valde att arbeta med andra saker istället tills jag har tid att fixa det.

### Vad jag ska göra nästa gång
Göra så att posts fungerar.

## 2019-04-11
### Vad jag har gjort
- Basic profilsidor
- Basic subs
- Lista av subs man kan klicka på för att gå till dem
- Ägare av subs
- (Bättre & mer CSS)

### Vilka problem jag haft
Visste inte hur jag skulle få ID:t från en nyss tillagd rad i SQL, så sökte upp det och hittade att man kunde använda sig av sqlite_sequence för att få det.

### Vad jag ska göra nästa gång
Fixa så att man kan ändra på about me och about sub, göra så att posts hamnar på subs.

## 2019-04-04
### Vad jag har gjort
Jag valde att arbeta med ett Reddit-liknande forum och har gjort en basic kodlayout och sidlayout. Jag gjorde också en CSS grid-layout, basic navigation och registrering & login.

### Vilka problem jag haft
Hade mest problem med CSS. Annars några felstavningar i koden och minor syntax errors som jag brukar ha som det är svårt att skriva om i detalj då de var så små.

### Vad jag ska göra nästa gång
Göra profilsidor och göra det möjligt att göra posts.

## 2019-03-28
Jag var i Sälen den här gången.

## 2019-03-21
Glömde skriva loggbok för den här gången, men det finns commits som beskriver någorlunda.