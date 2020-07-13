# Le système d'AFK
## Présentation
Le status d'**AFK** *(acronyme de l'anglais **A**way **F**rom **K**eyboard, littéralement "Éloigné du clavier")* correspond à être **absent en jeu**, et se matérialise par l'affichage du **préfixe** `[AFK]` devant notre pseudo, le tout en **gris**. Lorsqu'un joueur est **AFK**, il ne compte plus dans le **pourcentage de joueurs** devant dormir pour passer la nuit.

## Être ou ne pas être AFK
Lorsqu'un joueur ne réalise **aucune action** durant un certain temps *(5 minutes par défaut, modifiable selon la [[constante|Constantes]] [`AFK_TIME`](Constantes#liste-complète))*, nous sommes considéré comme **AFK**. En revanche, si le joueur bouge sa vision ou se reconnecte, le chronomètre est **réinitialisé**.
