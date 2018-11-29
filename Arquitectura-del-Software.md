# Arquitectura del Software

## Recursos que recomano:

* Domain Driven Design 

    * Llibres
        * Implementing Domain-Driven Design, de Vaughn Vernon. És un llibre escrit el 2014. Supera el d'Eric Evans. Exemples en Java. Introdueix molts temes moderns de programacio com Arquitectures Hexagonals, Command Segregation Principle, Event Source.

        * Domain-Driven Design: Tackling Complexity in the Heart of Software, Eric Evans. És un llibre del 2003. Va introduïr temes importants com els bounded context, que no han estat explotats fins 10 anys més tard. La meitat del llibre parla de enginyeria classica. La segona part és la innovadora.
    * Videos
        * [Listat de videos en castella](https://www.youtube.com/playlist?list=PLfgj7DYkKH3DjmXTOxIMs-5fcOgDg_Dd2)

    
* Clean Arquitecture
    
    * Videos
        * [Robert C Martin - Clean Architecture and Design] (https://www.youtube.com/watch?v=Nsjsiz2A9mg). Molta palla,  però les 4 transparències del final són importants. 

    * Links
        * [Robert C Martin -  Clean Architecture and Design] (https://blog.8thlight.com/uncle-bob/2012/08/13/the-clean-architecture.html)  
            * _"El nom d'alguna cosa declarada en un cercle exterior no ha de ser mencionat per el codi en un cercle interior"_

        * Carpetes:
            * controller: En aquesta carpeta hi han els controlladors, s'encarreguen de instanciar els Serveis
            * domain/model: En aquesta carpeta hi han les entitats. 
            * services: En aquesta capreta hi han els serveis que implementen casos d'ús. 
            * infrastructure: Bases de dades
                * Persistence: Aqui hi haurien d'haver-hi les classes repositories.

* Command Query Responsability Segregation
    * Llibres 
        * Exploring CQRS and Event Sourcing
        * Analysis of the Advantages and Disadvantages of the Command Query Responsibility Segregation Pattern (Document)

* Is Design Dead? de Martin Fowler.
[Link a l'article de Martin Fowler](http://martinfowler.com/articles/designDead.html#TheEnablingPracticesOfXp) 
  * Les pràctiques facilitadores de XP:
     Hi ha moltes parts facilitadores. Les principals són:
       * Les pràctiques de testing i
       * L'integració continua. 
       * L' altre part és el refactoring. La gent que refactoritza el seu codi de la disciplinada manera suggerida per XP, troba una diferència significativa en la efectivitat comparada si ho fas de manera ineficaç, si fas una reestructuració ad-hoc.

