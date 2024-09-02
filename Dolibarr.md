# Principes généraux

Cette application permet en partie la gestion de stock d’entrepôt de produits prédéfinis. Le convoyeur devra donc scanner un paquet afin de connaître son type et sa quantité, et l'envoyer à l'entrepôt approprié.

# Utilisation de l'API

Pour utiliser l'API Dolibarr, il faut avoir généré une clé API (lors de la création d'un utilisateur via l'interface administrateur).
Selon ces droits, cet utilisateur pourra voir accès notamment aux Produits, aux Stocks et aux Entrepôts.
Pour accéder à la liste des services disponibles, utiliser le lien suivant en remplaçant _[url]_ par l'url de votre Dolibarr :  `[url]/api/index.php/explorer`.
![image](https://github.com/user-attachments/assets/4caf24af-774a-4eaa-9e04-84f0da2c033f)


Pour faire appel aux différents services, l'url de base est `[url]/api/index.php/[nomService]`.

Dans le header, la clé API doit être renseignée, avec comme key **DOLAPIKEY**.

Si vous utiliser Postman, cela correspondra à l'image suivante : 
![Capture d'écran 2024-09-02 123714](https://github.com/user-attachments/assets/129a6f77-1adf-42d7-987a-9dae61257268)
