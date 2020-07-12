# Les constantes
## Présentation
Il existe des **constantes** définissant certains comportements dans le **DataPack**. Seuls les **administrateurs** de la survie peuvent les modifier, *manuellement*.

## Définir une constante
Les constantes sont stockées **dans le `scoreboard` `CONST`**. Pour **modifier** une constante *(selon ses contraintes)*, il faut donc faire :
```mcfunction
scoreboard players set <constante> CONST <valeur>
```
> *__Rappel :__ Toutes les valeurs sont des entiers relatifs sur 32 bits.*

## Liste complète
Constante | Valeur par défaut | Contraintes | Explications
:---:|:---:|:---:|:---
`AFK_TIME` | **6000** *(= 5 min)* | **≥ -1** | Nombre de ticks avant de **devenir [[AFK]]** *(rappel : 20 ticks = 1 seconde)*. `-1` pour **désactiver** le [[système d'AFK\|AFK]].
`NO_OVERWORLD` | **0** *(= faux)* | **0** *(faux)* ou **1** *(vrai)* | Booléen correspondant à la **désactivation de la [[dimension\|Dimensions]]** de l'`Overworld`.
`NO_END` | **0** *(= faux)* | **0** *(faux)* ou **1** *(vrai)* | Booléen correspondant à la **désactivation de la [[dimension\|Dimensions]]** de l'`End`.
`SLEEP_PERCENT` | **30** *(= 30%)* | **≥ 0** et **≤ 100** | **Pourcentage de personnes** [[non-AFK\|AFK]] se situant dans l'`Overworld` qui doivent **dormir** pour que [[la nuit passe\|Multiplayer Sleep]].
