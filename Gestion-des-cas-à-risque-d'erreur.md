## Légende

Intitulé : nom de l'erreur

Criticité :

- Haute
- Moyenne
- Faible

## Liste des erreurs

Liste des cas pouvant entraîner des erreurs

###  Erreurs électriques

| Intitulé           | Criticité | Solution
| :----------------- | :-------: | :------
| Coupure de courant | Haute     | Non pris en charge. Le système repart de son état initiale à chaque démarrage.


### Erreurs mécaniques

| Intitulé           | Criticité | Solution
| :----------------- | :-------: | :------
| Colis serrés sur le tapis empêchant le scan d'un ou plusieurs colis | Haute | Non pris en charge. Arrêt du système en cas d'erreur de lecture d'un colis. Nécessite une intervention externe.

### Erreurs réseau

| Intitulé           | Criticité | Solution
| :----------------- | :-------: | :------
| Impossibilité de connexion à un point d'accès | Haute | Affichage erreur. Arrêt du système. Nécessite intervention externe.
| API Dolibarr : Temps morts | Moyenne | Stockage des données à envoyer dans une liste. Si la liste est pleine, Arrêt du système.
| API Dolibarr : Non autorisé (clé d'API obsolète) | Moyenne | Affichage erreur. Arrêt du système. Nécessite intervention externe.