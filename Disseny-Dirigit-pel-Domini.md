# Agregats

Definició: Un agregat és un cluster d'objectes associats en que nosaltres tractem com a una unitat de canvis de dades.

Regles al aplicar a totes les transaccions:

* L' ENTITAT arrel té una identifiació global i és la responsable última  de chequejar els invariants.

* Les ENITITATs arrel tenen identificació global. Les ENTITATS de dintre dels limits tenen identitat local, únic dintre del agregat.

* Res fora dels límits del  AGGREGAT pot fer referència a alguna cosa de dintre que no sigui l'ENTITAT arrel.

* Els objectes dintre dels AGGREGATs poden tenir referència a altres AGREGATs arrel.

* Una operació d'esborrat ha de esborrar tot el que hi ha dintre dels límits del AGREGATS a la vegada.

* Quan un canvi a qualsevol objecte de dintre del AGREGAT és commitejat, tots els invariants de dintre de tot l'AGGREGAT ha de ser satisfet.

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
