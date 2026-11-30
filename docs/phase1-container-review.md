# Phase 1 — Revue des conteneurs existants

**Date :** 23 novembre 2026  
**Décision utilisateur :** conserver les trois conteneurs n8n actifs.  
**Règle d'exploitation :** aucun arrêt, redémarrage, suppression ou nettoyage des données existantes sans autorisation explicite.

## Inspection en lecture seule

| Conteneur | État observé | Persistance | Publication réseau | Redémarrage |
|---|---|---|---|---|
| `n8n` | Actif | Volume `n8n_data` vers `/home/node/.n8n` | `0.0.0.0:5678` et `[::]:5678` | `unless-stopped` |
| `nervous_lamarr` | Actif | Aucun volume monté | Aucun port hôte publié | `no` |
| `vigilant_herschel` | Actif | Aucun volume monté | Aucun port hôte publié | `no` |

Les trois conteneurs utilisent l'image `n8nio/n8n:latest`, avec la version applicative embarquée 2.48.6 au moment de l'inspection. Le conteneur `n8n` appartient au projet Compose `default`, dont les fichiers sont dans un répertoire temporaire Docker Desktop/Gordon, hors du dépôt CZoo Automation Hub. Les deux autres utilisent le réseau Docker `bridge` et ne portent pas de labels Compose. Leur propriétaire fonctionnel et leur éventuel usage en cours ne sont pas identifiés; ils sont donc conservés.

## Ressources observées

Instantané de `docker stats` :

- `n8n` : environ 337 Mio.
- `nervous_lamarr` : environ 317 Mio.
- `vigilant_herschel` : environ 376 Mio.
- Total des trois : environ 1,01 Gio.
- Limite mémoire Docker observée : environ 2,79 Gio.

Les mesures sont instantanées et peuvent varier. Le port TCP 5680 était libre lors du contrôle. Le port 5678 du conteneur `n8n` reste exposé sur toutes les interfaces; aucune modification n'a été faite.

## Adaptation CZoo Automation Hub

- La stack du Hub reste isolée dans son propre projet Compose, réseau et volumes.
- PostgreSQL local est plafonné à 384 Mio; n8n local à 768 Mio.
- n8n du Hub est prévu sur `127.0.0.1:5680`; PostgreSQL n'est pas publié sur l'hôte.
- Le fichier `.env` local a été créé à partir de `.env.example`; un mot de passe PostgreSQL et une clé de chiffrement n8n aléatoires ont été générés localement. Leurs valeurs ne sont ni affichées ni versionnées.
- Le fichier `.env` est exclu du dépôt par `.gitignore`.
- Aucun conteneur existant ni volume existant n'a été modifié.

## État d'exécution

La commande de démarrage de la stack dédiée a été lancée. Les images PostgreSQL et n8n sont en cours de téléchargement depuis le registre; la création effective des deux conteneurs et les tests HTTP/persistance restent à confirmer. Ne pas considérer le Hub comme opérationnel avant validation de `docker compose ps`, des health checks PostgreSQL et de l'interface locale.

## Points de sécurité et suite

1. Identifier plus tard le propriétaire et la fonction des deux conteneurs sans volume, sans les arrêter.
2. Vérifier l'authentification et les restrictions d'accès du service existant exposé sur toutes les interfaces; aucune modification sans autorisation.
3. Confirmer le démarrage du Hub dédié, son état de santé, son port loopback et la persistance après redémarrage contrôlé du seul Hub.
4. Préparer une sauvegarde/restauration des volumes dédiés au Hub.
5. Garder VPS, DNS, reverse proxy, TLS et production hors exécution jusqu'à validation des accès et du plan de sécurité.
