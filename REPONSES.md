# TP 2 : sécurité des données et des applications

## Exercice 1 : lancer l'application et repérer ses composants

| Service | Composant de Pignada | Données qu'il contient ou manipule | Adresse sur le poste | Volume |
|---|---|---|---|---|
| proxy | Frontal web (Nginx) devant l'API | Aucune donnée stockée, fait transiter les requêtes | http://127.0.0.1:8080 (8443 réservé à HTTPS) | Aucun |
| api | Application de suivi et API des chauffeurs (machines virtuelles) | Numéros de colis, comptes, jetons, photos de preuve | Joignable uniquement à travers proxy | Aucun |
| db | Base de données managée (PostgreSQL) | Clients (nom, adresse, téléphone, courriel), comptes utilisateurs, historique des livraisons | Joignable uniquement depuis les autres conteneurs | pignada_db-donnees |
| stockage | Stockage objet (SeaweedFS, compatible S3) | Photos de preuve et bons de livraison scannés (compartiment pignada-preuves) | http://127.0.0.1:8333 | pignada_stockage-donnees |

Composants de Pignada non reproduits : l'annuaire Active Directory, l'ERP et le serveur de fichiers du siège, la messagerie SaaS et le tunnel VPN entre le siège et le Cloud. L'application ne reproduit que la partie Cloud.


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


## Exercice 3 : chiffrer et signer un bon de livraison

**Échange du mot de passe :** le mot de passe doit passer par un autre canal que le fichier, par exemple un appel téléphonique, un SMS ou une remise en main propre, ou être convenu à l'avance. S'il est envoyé dans le même courriel que le fichier chiffré, toute personne qui intercepte ou lit ce courriel (boîte piratée, mauvais destinataire, Wi-Fi public) obtient à la fois le coffre et sa clé : le chiffrement ne protège plus rien. C'est la limite du chiffrement symétrique, le partage de la clé ; on la résout en pratique avec le chiffrement asymétrique, qui sert à transmettre la clé symétrique (chiffrement hybride).

**Pourquoi la vérification échoue après l'ajout d'un seul caractère :** la signature est l'empreinte SHA-256 du fichier, chiffrée avec la clé privée. À la vérification, OpenSSL recalcule l'empreinte du fichier reçu et la compare à celle contenue dans la signature. Une fonction de hachage a un effet avalanche : modifier un seul octet change complètement l'empreinte, comme le montre `sha256sum`. Les deux empreintes ne correspondent plus, la vérification échoue : la moindre modification est détectée (intégrité).

**Pourquoi la signature prouve que le bon vient de Pignada :** seule la clé privée de Pignada peut produire une signature que sa clé publique valide, et Pignada est seule à détenir cette clé privée. Une signature valide prouve donc l'origine du document (authenticité), et Pignada ne peut pas nier l'avoir signé (non-répudiation, menace M5). Si la clé privée était volée, l'attaquant pourrait signer de faux bons que tous les clients accepteraient comme authentiques, et les signatures ne prouveraient plus rien. Il faudrait révoquer la paire de clés, en générer une nouvelle, diffuser la nouvelle clé publique et vérifier les documents signés depuis le vol. D'où l'importance de protéger la clé privée (droits d'accès restreints, KMS ou HSM).

## Points à renforcer

