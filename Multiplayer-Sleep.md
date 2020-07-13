# Le système de nuit multijoueur
## Présentation
Ce système a pour but de **simplifier le passage de la nuit** en multijoueur. Le principe est simple : Lorsqu'un joueur **essaye de passer la nuit**, le jeu va vérifier si le **pourcentage de joueurs** [[non-AFK|AFK]] dans l'`Overworld` est **supérieur ou égal** à la valeur de la [[constante|Constantes]] [`SLEEP_PERCENT`](/Constantes#liste-complète) *(30 % par défaut)*.

## Les affichages
Afin de bien **visualiser** les différentes informations, de nombreux **affichages** sont présents à ce propos. Tous ces affichages ne sont normalement visibles que **la nuit**, si au **moins une personne** essaye de **dormir**.
### La `bossbar`
La barre de boss en haut de l'écran affiche le **nombre de personnes couchées**, ainsi que le **pourcentage** comparé au pourcentage requis. Lorsque la valeur est inférieure, la barre est **rouge**, lorsqu'il y a suffisamment de personnes qui dorment, elle devient **vert**.

### L'`actionbar`
La barre d'action en bas de l'écran affiche la **liste des personnes couchées et réveillées**, utile pour voir rapidement qui ne dort pas et devrait dormir.

### Les teams
Lorsqu'un joueur dans l'`Overworld` n'est pas [[AFK]], qu'il fait nuit et qu'au moins une personne dort, il est affecté à **une team** définissant la **couleur** de son pseudo ainsi qu'un petit **caractère**.
#### La team "Couché"
Les gens qui **dorment** sont affichés en vert avec une coche après leur pseudo.

#### La team "Réveillé"
Les gens qui **ne dorment pas** sont affichés en rouge avec une croix après leur pseudo.

### Les `title`
Des *"rapports d'évènements"* sont envoyés sous forme de message au milieu de l'écran pour indiquer le **début du passage de la nuit**, la **fin par interruption** *(quelqu'un s'est levé de son lit)* et la **fin par levée du jour**, chacun dans une couleur significative.
