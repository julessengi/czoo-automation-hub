# Phase 1 — État de préparation de l'infrastructure

**Date :** 23 novembre 2026  
**Périmètre :** audit local et préparation de la configuration Docker.  
**Statut :** configuration préparée et validée; démarrage du Hub reporté pour raison de capacité et d'isolation.

## 1. Environnement local confirmé

- Windows 10.
- Docker Desktop 4.94.0.
- Docker Engine 29.8.2, contexte `desktop-linux`.
- Docker Compose 5.5.1.
- Node.js 24.22.2.
- Mémoire visible par Windows : environ 5,90 Gio.
- Limite mémoire Docker observée : environ 2,79 Gio.

## 2. Conteneurs observés

Au moment du relevé, `docker ps` retournait huit conteneurs actifs :
- trois conteneurs utilisant `n8nio/n8n:latest`;
- un conteneur `n8n` publie `0.0.0.0:5678->5678` et `[::]:5678->5678`;
- le site `vitrine_czoo-web-1` sur `127.0.0.1:8080`;
- MySQL 8.4 et Mailpit liés au projet vitrine;
- deux autres conteneurs web/CI.

L'inspection du conteneur nommé `n8n` indique :
- version applicative embarquée : 2.48.6;
- image référencée : `n8nio/n8n:latest`;
- volume persistant : `n8n_data`;
- projet Compose `default`, lancé depuis un répertoire temporaire Docker Desktop/Gordon, pas depuis ce dépôt Hub.

Les deux autres conteneurs n8n n'ont pas de volume monté et ne présentent pas de labels de projet Compose dans l'inspection. Leur propriétaire fonctionnel reste à confirmer.

Au moment du relevé, les trois conteneurs n8n consommaient ensemble environ 1,06 Gio. Le MySQL du site vitrine consommait environ 433 Mio. Le démarrage d'une quatrième instance n8n et de PostgreSQL est reporté pour éviter une pression mémoire.

## 3. Risques à traiter avant lancement

- Le port n8n 5678 est publié sur toutes les interfaces IPv4 et IPv6. Cela élargit l'exposition réseau au-delà de loopback. Aucun changement de pare-feu ou de conteneur n'a été effectué.
- Le port local 5680 est libre au moment du test.
- Le Hub local est préparé pour publier n8n uniquement sur `127.0.0.1:5680`; PostgreSQL n'a aucun port hôte publié.
- Ne pas arrêter ni supprimer les conteneurs existants avant d'avoir identifié leur propriétaire et leur usage.

## 4. Fichiers préparés

- `compose/local/compose.yaml` : services dédiés n8n 2.48.8 et PostgreSQL 16.16-alpine.
- `.env.example` : noms des variables uniquement, avec valeurs de remplacement.
- Volumes nommés distincts pour PostgreSQL et les données n8n.
- Clé de chiffrement distincte à générer localement.
- Purge des exécutions prévue après 14 jours.
- `.gitignore` complété pour exclure les secrets, états locaux et fichiers de validation.

La version n8n 2.48.8 correspond à la version stable indiquée dans la documentation officielle consultée le 23 novembre 2026. Le tag PostgreSQL est fixé à 16.16-alpine.

## 5. Tests et limites

- Docker version : PASS.
- Docker Compose version : PASS.
- Liste des conteneurs : PASS.
- Inspection du conteneur n8n : PASS.
- Mesure de la mémoire des conteneurs : PASS.
- Disponibilité du port 5680 : PASS.
- Validation de `docker compose config --quiet` avec `.env.example` : PASS (code de sortie 0; aucun avertissement ni erreur).
- Démarrage du Hub local : NON EFFECTUÉ.
- Tests HTTP et persistance : NON EFFECTUÉS.
- Création d'un fichier `.env` réel : NON EFFECTUÉE.
- VPS, DNS, reverse proxy, TLS et sauvegardes de production : NON EFFECTUÉS.

## 6. Conditions de reprise

1. Confirmer l'usage des trois conteneurs n8n existants, notamment celui qui possède le volume persistant.
2. Déterminer si les deux conteneurs n8n sans volume sont temporaires et peuvent être arrêtés par leur propriétaire; aucune suppression sans autorisation.
3. Décider si la limite mémoire Docker doit être augmentée ou si une instance existante peut être réaffectée sans perturber d'autres outils.
4. Générer localement les secrets et créer `.env`, sans les versionner.
5. Démarrer le Hub dédié sur 5680 après arbitrage, puis tester l'accès loopback, la base PostgreSQL et la persistance.
6. Préparer et tester la sauvegarde/restauration dans un environnement isolé.
7. Reporter toute action VPS/DNS jusqu'à confirmation des accès, de l'IP et de la politique de sécurité.

Aucun conteneur existant, volume, DNS, VPS ou base de production n'a été modifié.
