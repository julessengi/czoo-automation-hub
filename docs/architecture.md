# Architecture — CZOO Automation Hub

## Périmètre

Le Hub est un système d'orchestration séparé du site public et de sa Newsletter. n8n exécute les automatisations; PostgreSQL conserve uniquement les données d'état gérées par n8n. La base MySQL cPanel reste la source de vérité métier.

## Environnements

| Local | Production |
|---|---|
| Windows 10 et Docker Desktop | VPS Linux, distribution à confirmer |
| n8n et PostgreSQL locaux | n8n, PostgreSQL et reverse proxy |
| Données synthétiques, endpoints de test | `automation.ccclezoo.cd`, après validation DNS et TLS |
| Clé n8n locale indépendante | Clé n8n production indépendante |
| Secrets locaux non versionnés | Secrets production gérés hors dépôt |

## Flux conceptuels

```text
Administrateur --HTTPS--> Reverse proxy --> UI n8n
Services autorisés --HTTPS--> Reverse proxy --> Webhooks n8n
n8n --> PostgreSQL (réseau privé, état n8n uniquement)
n8n --TLS/compte à privilèges minimaux--> MySQL Newsletter cPanel
n8n --> SMTP / OpenAI (credentials propres à l'environnement)
```

Le flux MySQL réel, son TLS, la connectivité distante et les permissions doivent être confirmés avant tout test. Les workflows ne gèrent pas de DDL ni de migrations MySQL.

## Isolation et secrets

- Ne publier que les ports nécessaires au reverse proxy; PostgreSQL et le port n8n restent privés.
- Protéger l'interface d'administration et définir séparément les routes de webhooks nécessaires.
- Configurer TLS et cookies sécurisés derrière le proxy.
- Générer une clé `N8N_ENCRYPTION_KEY` distincte par environnement; conserver la clé de production dans un stockage de secrets avec accès restreint et sauvegarde protégée.
- Les exports JSON de workflows sont revus pour exclure credentials, tokens, données d'exécution et données personnelles.

## Hors périmètre actuel

Aucune topologie réseau, adresse IP, version d'image, identité des fournisseurs SMTP/OpenAI ou politique d'accès/VPN n'est présumée. La mise en œuvre attend ces décisions.
