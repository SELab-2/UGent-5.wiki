# Vereiste en verboden bestanden

...

# Automatische Testen

Als er extra checks moeten uitgevoerd worden om een indiening van een student te aanvaarden, kan je als lesgever automatische tests laten lopen wanneer een indiening gemaakt wordt. Deze tests zullen runnen in een [Docker](https://docs.docker.com/) container op onze server.

We voorzien hiervoor twee mogelijkheden: tests met de [standaard Docker image]() of met een [eigen Docker image]().

## Welke methode gebruik ik best?

In de standaard image zijn verschillende tools en programma's voorzien. Een lijst daarvan vind je [hier](). Je uploadt een of meerdere scripts die elke keer uitgevoerd zullen worden in een container van deze image wanneer een indiening gemaakt wordt. We raden aan om deze methode te gebruiken indien mogelijk.

Als je voor het uitvoeren van de testscripts bijkomende programma's nodig hebt, kan je een eigen image laten bouwen op onze server met behulp van een [Dockerfile](https://docs.docker.com/reference/dockerfile/).

> [!NOTE]
> Installeer nooit programma's in een testscript. Dit zal namelijk elke keer gebeuren wanneer het script wordt uitgevoerd. Installeer nodige tools in de Dockerfile. Een minimaal voorbeeld kan je [hier] vinden.

## Default image

