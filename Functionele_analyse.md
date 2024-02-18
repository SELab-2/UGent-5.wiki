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
## Conceptendiagram:
![concepten](https://github.com/SELab-2/UGent-5/assets/55666730/2e9bdf35-e89d-4f32-9d1b-c928a4f7cbea)
