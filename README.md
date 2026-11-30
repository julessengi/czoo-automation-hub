# CZOO Automation Hub

> Dépôt distinct du site public `vitrine_czoo`. Phase 1 en préparation; aucun déploiement de production n'est autorisé à ce stade.

Le Hub orchestre les workflows n8n. PostgreSQL conserve l'état interne de n8n. Les données métier de la Newsletter restent dans le MySQL cPanel existant. Aucune migration métier MySQL n'est incluse.

## Environnements

- **Local :** Windows 10 + Docker Desktop; configuration dédiée dans `compose/local/compose.yaml`.
- **Production :** VPS Linux à confirmer, n8n, PostgreSQL et reverse proxy HTTPS; aucune configuration de production exécutable n'est encore validée.
- **Sous-domaine cible :** `automation.ccclezoo.cd`, après confirmation du VPS, du DNS et des accès.

## Règles de sécurité

1. Secrets dans `.env` ou dans un gestionnaire de secrets, jamais dans Git.
2. Clé `N8N_ENCRYPTION_KEY` distincte par environnement.
3. PostgreSQL non publié sur Internet.
4. Interface n8n limitée à l'accès autorisé; webhooks séparés et authentifiés.
5. Compte MySQL dédié avec privilèges minimum; aucune migration ou DDL depuis n8n.
6. Sauvegardes chiffrées et restauration testée avant exploitation.

## État de phase 1

Voir [rapport de préparation](docs/phase1-readiness.md). Plusieurs conteneurs n8n tournent déjà sur le poste; le Hub dédié n'a pas été démarré pour éviter les doublons et les conflits avant identification des instances.

## Structure

- `compose/local/` : configuration de développement local.
- `compose/production/` : préparation VPS, à valider.
- `proxy/nginx/` : configuration proxy à préparer après confirmation du choix Nginx.
- `n8n/workflows/` : workflows exportés sans secrets ni données personnelles.
- `scripts/` : sauvegarde, restauration et diagnostic.
- `tests/` : contrôles statiques et fonctionnels.
- `docs/` : architecture et exploitation.
