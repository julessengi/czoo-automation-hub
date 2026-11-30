# Reverse proxy

Emplacement réservé à une configuration Nginx si ce choix est validé. Traefik reste une alternative ouverte.

La future configuration devra servir `automation.ccclezoo.cd`, rediriger HTTP vers HTTPS, appliquer TLS et les en-têtes proxy requis, protéger l'interface d'administration, et transporter les webhooks HTTPS nécessaires. Aucun domaine ou certificat n'est encore provisionné.
