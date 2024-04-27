# Vereiste en verboden bestanden

...

# Automatische Testen

Als er extra checks moeten uitgevoerd worden om een indiening van een student te aanvaarden, kan je als lesgever automatische tests laten lopen wanneer een indiening gemaakt wordt. Deze tests zullen runnen in een [Docker](https://docs.docker.com/) container op onze server.

We voorzien hiervoor twee mogelijkheden: tests met de [standaard Docker image]() of met een [eigen Docker image]().

## Welke methode gebruik ik best?

In de standaard image zijn verschillende tools en programma's voorzien. Een lijst daarvan vind je [hier](). Je uploadt een of meerdere scripts die elke keer uitgevoerd zullen worden in een container van deze image wanneer een indiening gemaakt wordt. We raden aan om deze methode te gebruiken indien mogelijk.

Als je voor het uitvoeren van de testscripts bijkomende programma's nodig hebt, kan je een eigen image laten bouwen op onze server met behulp van een [Dockerfile](https://docs.docker.com/reference/dockerfile/). Gebruik deze methode wanneer de voorziene tools van de standaard image ontoereikend zijn.

> [!IMPORTANT]
> Installeer nooit programma's in een testscript. Dit zal namelijk elke keer opnieuw gebeuren wanneer het script wordt uitgevoerd. Installeer nodige tools in de Dockerfile. Een minimaal voorbeeld kan je [hier]() vinden.

## Standaard image

Om de standaard image te gebruiken, upload je een of meerdere scripts bij of na het aanmaken van een project. De enige vereiste is dat er een bestand `run` aanwezig is. Dit bestand wordt automatisch aangeroepen en dient als entrypoint om eventuele andere testscripts te laten lopen.

Dit kan heel eenvoudig zijn. Om een testscript `test.py` te runnen, is de inhoud van `run` gewoon:

```bash
python test.py
```

De standaard image zal de testscripts kopiëren naar de homedirectory van de container. De indiening van de student zal zich bevinden in `~/submission`. De structuur van de homedirectory ziet er dan bijvoorbeeld zo uit:

```
.
├── run
├── submission
│      └── submission.py
└── test.py
```

