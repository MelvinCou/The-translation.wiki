## Légende

Intitulé : nom de l'erreur

Criticité :

- Haute
- Moyenne
- Faible

## Liste des erreurs

Liste des cas pouvant entraîner des erreurs

###  Erreurs électriques

| Intitulé           | Criticité | Solution | Impact
| :----------------- | :-------: | :------  | :-----
| Coupure de courant | Haute     | Persistance dans la flash du SoC | Risque d'incohérences générales.

### Erreurs mécaniques

| Intitulé           | Criticité | Solution | Impact
| :----------------- | :-------: | :------  | :-----
| Colis serrés sur le tapis empêchant le scan d'un ou plusieurs colis | Haute | En cas d'erreur répétée de lecture, ou aucun colis lu depuis un certain temps : affichage erreur. <br> Nécessite une intervention externe. | Arrêt de la chaîne. Elle reprend lorsque la lecture est effective.
| Colis scanné mais "perdu" | Haute | Si le colis scanné n'est pas arrivé au capteur fin de course au bout de X temps : affichage erreur. <br> Nécessite une intervention externe. | Arrêt de la chaîne.

### Erreurs réseau

| Intitulé           | Criticité | Solution | Impact
| :----------------- | :-------: | :------  | :-----
| Impossibilité de connexion à un point d'accès | Haute | Affichage erreur. Nécessite intervention externe. | Arrêt de la chaîne.
| API Dolibarr : Temps morts | Moyenne | Stockage des données à envoyer dans une file FIFO et envoi au fur et à mesure  | Si le capteur de présence détecte un colis mais qu'il n'a pas encore eu d'indication de direction à prendre, Arrêt de la chaîne. <br> Si la liste est pleine, arrêt de la chaîne.
| API Dolibarr : Non autorisé (clé d'API obsolète) | Moyenne | Affichage erreur. Nécessite intervention externe.  | Arrêt de la chaîne.

### Erreurs Gestion

| Intitulé           | Criticité | Solution | Impact
| :----------------- | :-------: | :------  | :-----
| Dolibarr retourne excès en stock | Moyenne | Affichage erreur du colis à enlever de la chaîne. Nécessite intervention externe. | Arrêt de la chaîne.
| Problème Configuration  | Haute | Si une des machines à état n'est pas prête au bout de X temps mais que les autres oui, afficher message d'erreur et reboot. | La chaîne ne peut pas démarrer tant que tout n'est pas prêt.

## Diagramme

[Documentation Mermaid](https://mermaid.js.org/syntax/sequenceDiagram.html)

```mermaid
sequenceDiagram
    Alice->>John: Hello John, how are you?
    John-->>Alice: Great!
    Alice-)John: See you later!
```