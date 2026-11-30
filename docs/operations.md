# Opérations — préparation

Ce document est un plan, pas une procédure d'exploitation prête à exécuter. Le VPS, sa distribution, son adresse IP, le DNS, le reverse proxy et les secrets restent à confirmer.

## DNS et accès

1. Confirmer le propriétaire de la zone DNS et l'adresse IPv4 publique stable du VPS.
2. Examiner les enregistrements et TTL existants; consigner le retour arrière.
3. Après autorisation, créer `automation.ccclezoo.cd` vers l'adresse confirmée; configurer AAAA seulement si une IPv6 publique correcte est confirmée.
4. Installer le reverse proxy retenu, limiter les ports Internet à 80/443 et sécuriser l'accès SSH selon la politique du Centre.
5. Obtenir et vérifier un certificat TLS, renouvellement automatique et redirection HTTP vers HTTPS.
6. Protéger l'UI n8n; laisser accessibles uniquement les webhooks prévus et sécurisés.

**Aucune étape ci-dessus n'a été exécutée.**

## Sauvegarde et restauration à implémenter

- Sauvegarder PostgreSQL et les données/fichiers n8n nécessaires à la restauration.
- Chiffrer avant transfert hors VPS; définir une rétention approuvée.
- Sauvegarder la clé de chiffrement n8n séparément, de façon protégée et avec accès contrôlé.
- Ajouter un test périodique de restauration dans un environnement isolé.
- Documenter RPO/RTO et les responsables avant mise en production.

## Changements en production

Pas de migration MySQL, transfert, changement DNS ou déploiement sans approbation explicite. Les credentials locaux et les jeux de tests ne sont jamais promus tels quels.
