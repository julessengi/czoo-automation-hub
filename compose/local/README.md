# Compose local

Configuration préparée pour un environnement local isolé :
- n8n `2.48.8`;
- PostgreSQL `16.16-alpine`;
- interface publiée uniquement sur `127.0.0.1:5680`;
- aucun port hôte publié pour PostgreSQL;
- volumes persistants propres au Hub;
- secrets attendus dans le fichier racine `.env`, jamais dans Git.

## Préparation

1. Copier `.env.example` vers `.env`.
2. Remplacer le mot de passe PostgreSQL et la clé n8n par des valeurs aléatoires uniques.
3. Vérifier que le port local 5680 est libre.
4. Valider la configuration avec :
   `docker compose --env-file .env -f compose/local/compose.yaml config --quiet`
5. Démarrer uniquement après audit des conteneurs n8n déjà actifs :
   `docker compose --env-file .env -f compose/local/compose.yaml up -d`

**Important :** plusieurs conteneurs n8n existent déjà sur le poste, dont un publié sur toutes les interfaces au port 5678. Ne pas arrêter, supprimer ou recréer ces conteneurs sans identifier leur propriétaire et leur usage.

Le profil local utilise HTTP sur loopback; `N8N_SECURE_COOKIE=false` est réservé à cet usage local. En production, HTTPS et les cookies sécurisés sont obligatoires.
