# Captures authentiques — Épisode 14

**Séances des 3 et 4 décembre 2026 · 32 captures**

Captures originales de la séance, sélectionnées, recadrées ou masquées lorsque nécessaire. Aucun résultat n'a été reconstitué. Les formulaires intermédiaires ne constituent pas une preuve de configuration finale. Les captures exposant un mot de passe par défaut ou des données cryptographiques inutiles ne sont pas publiées. Les adresses privées et le nom du domaine fictif sont conservés pour permettre de comprendre le laboratoire.

[Retour au compte rendu](../README.md)

## Réseau et préparation

### 01 — Interfaces WAN et LAN actives ; adresses MAC et IPv6 link-local masquées.

![Interfaces WAN et LAN actives ; adresses MAC et IPv6 link-local masquées.](01-interfaces-wan-lan.webp)

### 02 — Formulaire de CA avant saisie finale : RSA 2048, SHA-256 et durée proposés par défaut.

![Formulaire de CA avant saisie finale : RSA 2048, SHA-256 et durée proposés par défaut.](02-parametres-ca.webp)

### 03 — Identification du domaine, du DN et de DC1 ; commandes réussies.

![Identification du domaine, du DN et de DC1 ; commandes réussies.](03-informations-active-directory.webp)

## Préparation du certificat LDAPS

### 04 — Test TCP 636 local positif sur la boucle IPv6 ; ne valide pas TLS.

![Test TCP 636 local positif sur la boucle IPv6 ; ne valide pas TLS.](04-port-636-local.webp)

### 05 — Magasin Personnel de l’ordinateur initialement vide.

![Magasin Personnel de l’ordinateur initialement vide.](05-magasin-machine-vide.webp)

### 06 — Magasin Personnel du service NTDS initialement vide.

![Magasin Personnel du service NTDS initialement vide.](06-magasin-ntds-vide.webp)

### 07 — Formulaire de signature avant modification des paramètres : Server Certificate, SAN et durée restent à renseigner à ce stade.

![Formulaire de signature avant modification des paramètres : Server Certificate, SAN et durée restent à renseigner à ce stade.](07-formulaire-signature-csr.webp)

### 08 — Demande CSR et deux certificats publics transférés sur DC1.

![Demande CSR et deux certificats publics transférés sur DC1.](08-certificats-transferes.webp)

### 09 — Certificat initial installé dans le magasin Personnel, délivré par ALPINA-LDAPS-CA (usage client seul constaté le lendemain).

![Certificat initial installé dans le magasin Personnel, délivré par ALPINA-LDAPS-CA (usage client seul constaté le lendemain).](09-certificat-installe.webp)

## Diagnostic et correction DNS

### 10 — Échec initial de résolution DNS depuis pfSense.

![Échec initial de résolution DNS depuis pfSense.](10-dns-echec-initial.webp)

### 11 — Requête directe vers DC1 : NOERROR et adresse 10.10.10.10.

![Requête directe vers DC1 : NOERROR et adresse 10.10.10.10.](11-dns-direct-dc1.webp)

### 12 — Résolveur local : NXDOMAIN et SOA de test., avant correction.

![Résolveur local : NXDOMAIN et SOA de test., avant correction.](12-dns-resolveur-nxdomain.webp)

### 13 — Résolveur local après correction : NOERROR, ANSWER: 1, 10.10.10.10.

![Résolveur local après correction : NOERROR, ANSWER: 1, 10.10.10.10.](13-dns-resolu.webp)

## Diagnostic TLS et Schannel

### 14 — Échec de négociation TLS 1.2 malgré la connexion TCP ; aucun certificat reçu.

![Échec de négociation TLS 1.2 malgré la connexion TCP ; aucun certificat reçu.](14-tls-echec.webp)

### 15 — Journal Schannel 36886, processus lsass ; première occurrence conservée.

![Journal Schannel 36886, processus lsass ; première occurrence conservée.](15-schannel-36886.webp)

### 16 — Fournisseur SChannel, droits SYSTEM et test de chiffrement ; identifiant du conteneur de clé masqué.

![Fournisseur SChannel, droits SYSTEM et test de chiffrement ; identifiant du conteneur de clé masqué.](16-cle-privee-verification.webp)


## Correction du certificat et négociation TLS — 4 décembre

### 17 — Certificat initial : authentification client uniquement, sans EKU serveur.

![Certificat initial : authentification client uniquement, sans EKU serveur.](17-eku-client-incorrect.webp)

### 18 — Nouveau certificat : EKU Server Authentication présent, validité de 180 jours.

![Nouveau certificat : EKU Server Authentication présent, validité de 180 jours.](18-eku-serveur-corrige.webp)

### 19 — Les deux certificats sont associés à leur clé privée ; le nouveau autorise l'authentification serveur.

![Les deux certificats sont associés à leur clé privée ; le nouveau autorise l'authentification serveur.](19-certificats-cle-privee.webp)

### 20 — TLS 1.3 établi depuis pfSense ; la confiance de la CA n'est pas encore vérifiée par ce test OpenSSL.

![TLS 1.3 établi depuis pfSense ; la confiance de la CA n'est pas encore vérifiée par ce test OpenSSL.](20-negociation-tls13.webp)

## Authentification LDAP et groupe AD

### 21 — Simple Bind : erreur LDAP 49, sous-code 773 (changement de mot de passe obligatoire).

![Simple Bind : erreur LDAP 49, sous-code 773 (changement de mot de passe obligatoire).](21-ldap-erreur-773.webp)

### 22 — Simple Bind réussi après correction du compte de service.

![Simple Bind réussi après correction du compte de service.](22-ldap-bind-reussi.webp)

### 23 — Authentification de test.gre réussie via ALPINA-AD-LDAPS ; champ mot de passe masqué.

![Authentification de test.gre réussie via ALPINA-AD-LDAPS ; champ mot de passe masqué.](23-authentification-ad.webp)

### 24 — DN du groupe de sécurité GG_VPN_Users.

![DN du groupe de sécurité GG_VPN_Users.](24-groupe-vpn.webp)

## Configuration et export OpenVPN

### 25 — Serveur OpenVPN créé par l'assistant, avant passage au mode SSL/TLS + User Auth.

![Serveur OpenVPN créé par l'assistant, avant passage au mode SSL/TLS + User Auth.](25-serveur-openvpn.webp)

### 26 — Installation du paquet openvpn-client-export réussie.

![Installation du paquet openvpn-client-export réussie.](26-installation-client-export.webp)

### 27 — Certificat test.gre disponible à l'export avec authentification externe.

![Certificat test.gre disponible à l'export avec authentification externe.](27-export-certificat-client.webp)

## Tests d'accès distant et supervision

### 28 — Poste Windows 11 sur le réseau extérieur simulé VMware NAT, 10.50.10.129/24.

![Poste Windows 11 sur le réseau extérieur simulé VMware NAT, 10.50.10.129/24.](28-reseau-exterieur.webp)

### 29 — Ping DC1 avant et après connexion : 100 % puis 0 % de pertes.

![Ping DC1 avant et après connexion : 100 % puis 0 % de pertes.](29-ping-avant-apres.webp)

### 30 — OpenVPN Connect : tunnel établi, IP virtuelle 10.20.20.2, UDP 1194.

![OpenVPN Connect : tunnel établi, IP virtuelle 10.20.20.2, UDP 1194.](30-tunnel-connecte.webp)

### 31 — Accès au portail GLPI interne via le tunnel depuis le réseau NAT.

![Accès au portail GLPI interne via le tunnel depuis le réseau NAT.](31-glpi-via-vpn.webp)

### 32 — Supervision pfSense : test.gre connecté, AES-256-GCM, trafic bidirectionnel.

![Supervision pfSense : test.gre connecté, AES-256-GCM, trafic bidirectionnel.](32-supervision-openvpn.webp)

[Retour au compte rendu](../README.md)
