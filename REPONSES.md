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

## Exercice 2 : exploiter les failles et les relier aux causes de vol de données

| Faille | Données exposées | Cause du support de cours | Menace de la séance précédente |
|---|---|---|---|
| A : injection SQL sur /api/suivi | Toute la base : noms, téléphones, adresses et villes des 20 clients, puis identifiants, rôles et empreintes de mots de passe des 4 comptes | Faille applicative | M8 (injection SQL, divulgation d'information) |
| B : compartiment pignada-preuves public | Tous les bons de livraison (PDF) et toutes les photos de preuve, listables et téléchargeables sans clé | Mauvaise configuration | M7 (droits trop larges sur le stockage objet) |
| C : mot de passe admin trivial (pignada) | Accès complet au compte administrateur, donc à toutes ses fonctions et données | Authentification faible (et facteur humain dans le choix du mot de passe) | M11 (vol des identifiants d'un administrateur) |
| D : route /api/admin/clients sans contrôle du rôle | Liste complète des clients avec adresses, téléphones et courriels, accessible à un simple chauffeur | Faille applicative (contrôle d'accès manquant) | M6 (élévation de privilèges) |

**Pourquoi le message d'erreur aide l'attaquant :** l'API renvoie telle quelle l'erreur de PostgreSQL. Elle révèle que la base est PostgreSQL, montre le texte de la requête (`SELECT ... FROM livraisons WHERE numero = '...'`) et prouve que la saisie est collée directement dans la requête. L'attaquant sait alors que l'injection est possible, combien de colonnes la requête renvoie et sous quelle forme construire son UNION. Une application bien conçue renvoie un message générique à l'utilisateur et garde le détail de l'erreur dans ses journaux.

**Trois mesures contre la faille C (d'après la stratégie R2) :**
1. Imposer un mot de passe long et robuste au compte admin, et la double authentification (MFA) pour les administrateurs (préventive).
2. Remplacer le compte générique « admin » par des comptes nominatifs aux droits limités au strict nécessaire (préventive).
3. Limiter les tentatives de connexion (blocage temporaire après plusieurs échecs), journaliser les connexions et alerter sur les échecs répétés ou les connexions inhabituelles (détection).
