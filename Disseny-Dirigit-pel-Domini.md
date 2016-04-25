# Agregats

Definició: Un agregat és un cluster d'objectes associats en que nosaltres tractem com a una unitat de canvis de dades.

# Repositoris

Hi han diferents maneres de obtenir  una referència a un objecte:

1. Crear l'objecte.

2. A través d'una associació.

3. Reconstruïr-lo mitjançant una consulta a una base de dades.


Un REPOSITORI representa tots els objectes d'un cert tipus com un conjunt. Funciona com una col.lecció, excepte amb un sistema més elaborat de capacitat de consulta.

El REPOSITORI obté l'objecte que s'ha demanat, ENCAPSULANT la maquinària de les queries de la base de dades i el mapeig de les METADATA.

L'ús de REPOSITORIS te moltes aventatges incloent les següents:

* Els clients veuen un model simple per obtenir objectes persistents i gestionar el seu cicle de vida.

* Deslliguen l'aplicació i el disseny del domini DE:
 
 * La estratègia de persistència.

 * Estratègies múltiples de de base de dades.

 * Múltiple orígens de dades.
