# La désactivation de dimensions
## Présentation
Cette fonctionnalité permet d'**activer** ou **désactiver** les dimensions de l'`Overworld` et de l'`End`. Lorsqu'un joueur pénètre une **dimension désactivée**, il est automatiquement **téléporté au spawn** *(`21.5 75 51.5` dans le `Nether`)*.

## Contrôle
Les **Administrateurs du survie** peuvent **contrôler le blocage** des dimensions grâce aux deux [[constantes]] [`NO_OVERWORLD`](Constantes#liste-complète "Voir la constante NO_OVERWORLD") et [`NO_END`](Constantes#liste-complète "Voir la constante NO_END").

Une valeur de `0` *(faux)* sur une constante signifie que la dimension correspondante **n'est pas** désactivée *(donc activée)*, et `1` *(vrai)* qu'elle **est** désactivée.
