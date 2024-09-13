# Fonctionnement du système

```mermaid
sequenceDiagram
    participant M as Moteur convoyeur
    participant C as Controlleur
    participant CR as Capteur RFID
    participant D as API Dolibarr
    participant SM as Servomoteur destination
    participant CF as Capteur fin
   
    critical Initialisation
        C-->C: Saisie et/ou lecture de la configuration
    end
    
    C->>M: Allumer moteur
    activate M

    note over C,SM: Plusieurs colis peuvent être presents,<br/>la sequence s’exécute en parallèle

    loop Pour chaque packet
        CR->>C: Scan tag RFID
        C->>D: Envoi tag produit
        D-->>C: Réponse Entrepôt
        alt destination valide
            C->>SM: Bouger vers destination
        else destination valide / erreur API
            C->>SM: Bouger vers destination par défaut
            C-->C: Signaler erreur
        end
        C->>D: Création stock mouvement
        D-->>C: Réponse création
        break Erreur API
            C->>M: Arrêt moteur
            C-->C: Signaler erreur critique
        end
        critical Attendre passage du colis
            CF->>C: colis à atteint la fin
        option Timeout (aucune réponse)
            C->>M: Arrêt moteur
            C-->C: Signaler erreur critique
        end
    end
    deactivate M
```

# Liens

[Documentation Diagrammes Mermaid](https://mermaid.js.org/syntax/sequenceDiagram.html)