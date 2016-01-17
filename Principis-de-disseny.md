# Principis de disseny

* Identificar els aspectes de la teva aplicació que poden canviar i separar-los dels aspectes que no canviaran.

* Programa prioritzant  interfícies per davant de les implementacions.

`  Map<String, Feeling> list = new HashMap<>();`

Molt millor que:
`  HashMap<String, Feeling> list = new HashMap<>();`

Un algre exemple amb llistes:

` List<Command> list;`

  `public MacroCommand() {`
    `list = new ArrayList<Command>();`
  `}`


* Favor compisition, abans que  l'herència.

* Esforça't per mantenir dissenys cohesionats de manera fluixa entre objectes que interactuen.

* Prncipi del mínim coneixement: parla només amb els teus amics inmediats.

* Principi de Hollywood; No ens truquis, ja et trucarem nosaltres. 