<!--
```
@startuml concepten
class Admin
class Lesgever
class Student
class Groep
class Vak
class Project
class Indiening

Admin - Lesgever
Admin - Student
Lesgever -- Student
Student - Groep
Lesgever - Vak
Student -- Vak
Vak - Project
Groep -- Project
Student -- Indiening
Groep -- Indiening
Project -- Indiening
@enduml
```
-->

## Algemeen

De webapplicatie is een platform waarop studenten indieningen kunnen doen voor projecten. Gebruiksvriendelijkheid voor lesgever en student staat centraal.

## Conceptendiagram
![concepten](https://github.com/SELab-2/UGent-5/assets/55666730/07fe9409-5bed-4ae0-b42a-4e941dc1b83a)

## Gebruikers
 - moeten kunnen aanmelden met CAS
 - soorten gebruikers
    - lesgevers
    - studenten
    - admin
      - kan lesgevers aanduiden (eventueel automatisch)

### Lesgever
 - projecten beheren
    - projecten aanmaken (naam, vak, optionele deadline)
    - medelesgevers aanstellen
    - studenten toekennen aan project
    - zichtbaarheid beheren
 - overzicht van status ingediende projecten opvragen
 - downloaden projecten + status


### Student
 - onbeperkt indienen op zichtbare projecten
 - zeker zijn dat wat ingediend is aan basisvereisten voldoet

## Automatische controle
 - basisvereisten controleren
   - vereiste bestandsextenties
   - uitgesloten extenties in zip-bestanden
 - script uitvoeren in dockerfile
   - uitvoeren van testen
   - compileren van code
   - gegenereerde artifacts als download aanbieden

## Overige specificaties
 - ondersteuning voor engels en nederlands


## Nice to haves
 - samenwerken in groepen
   - een indiening per groep
   - alle groepsleden kunnen oplossing zien
 - koppeling met Ufora
   - doorgeven punten
   - ingeschreven studenten ophalen
   - ...
