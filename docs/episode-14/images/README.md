# Captures authentiques — Épisode 14

**Séance du 3 décembre 2026 · 16 captures**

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

### 09 — Certificat serveur installé dans le magasin Personnel, délivré par ALPINA-LDAPS-CA.

![Certificat serveur installé dans le magasin Personnel, délivré par ALPINA-LDAPS-CA.](09-certificat-installe.webp)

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

[Retour au compte rendu](../README.md)
