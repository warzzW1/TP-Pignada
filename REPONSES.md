# TP 2 : sécurité des données et des applications

## Exercice 1 : lancer l'application et repérer ses composants

| Service | Composant de Pignada | Données qu'il contient ou manipule | Adresse sur le poste | Volume |
|---|---|---|---|---|
| proxy | Frontal web (Nginx) devant l'API | Aucune donnée stockée, fait transiter les requêtes | http://127.0.0.1:8080 (8443 réservé à HTTPS) | Aucun |
| api | Application de suivi et API des chauffeurs (machines virtuelles) | Numéros de colis, comptes, jetons, photos de preuve | Joignable uniquement à travers proxy | Aucun |
| db | Base de données managée (PostgreSQL) | Clients (nom, adresse, téléphone, courriel), comptes utilisateurs, historique des livraisons | Joignable uniquement depuis les autres conteneurs | pignada_db-donnees |
| stockage | Stockage objet (SeaweedFS, compatible S3) | Photos de preuve et bons de livraison scannés (compartiment pignada-preuves) | http://127.0.0.1:8333 | pignada_stockage-donnees |

Composants de Pignada non reproduits : l'annuaire Active Directory, l'ERP et le serveur de fichiers du siège, la messagerie SaaS et le tunnel VPN entre le siège et le Cloud. L'application ne reproduit que la partie Cloud.

## Points à renforcer
