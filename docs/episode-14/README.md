# Épisode 14 — VPN nomade OpenVPN et authentification Active Directory (V2)

**Session du 3 décembre 2026 — Formation AIS — travaux en cours**

[**Voir les 16 captures authentiques de la séance**](images/README.md)

## Besoin et périmètre

Je reprends le laboratoire VMware du siège fictif d'ALPINA RETAIL pour permettre à un salarié nomade d'accéder à des ressources internes via OpenVPN sur pfSense. Le TP est adapté du cours Studi « Administrer des accès distants sécurisés (VPN) », pages 8 à 21. Le cours prévoit une authentification locale ; j'ai choisi une authentification Active Directory via LDAPS comme approfondissement. Le tunnel OpenVPN n'est pas encore configuré ni testé.

## Architecture

| Composant | Configuration observée |
|---|---|
| pfSense WAN (em0) | 10.50.10.128/24, DHCP, passerelle 10.50.10.2 |
| pfSense LAN (em1) | 10.10.10.1/24 |
| DC1 | 10.10.10.10 — DC1-GRE-SIEGE.ironman.test |
| Domaine AD | ironman.test — DC=ironman,DC=test |
| Tunnel VPN | 10.20.20.0/24 proposé, non configuré |
| Transport VPN | UDP 1194 prévu, non configuré |

```text
Poste nomade (VM à préparer)
          |
          | OpenVPN / UDP 1194 (prévu)
          |
   WAN em0 : 10.50.10.128
        pfSense
   LAN em1 : 10.10.10.1
          |
          | LDAPS / TCP 636 (en dépannage)
          |
   DC1 : 10.10.10.10
   AD DS / DNS : ironman.test
```

Le test sera réalisé dans VMware, sans exposition sur Internet ni redirection de port sur la box physique.

![WAN et LAN opérationnels](images/01-interfaces-wan-lan.webp)

*Interfaces WAN et LAN ; adresses MAC et IPv6 link-local masquées.*

## 1. Préparation de la PKI

Deux autorités internes ont été créées dans pfSense :
- ALPINA-VPN-CA : dédiée aux futurs certificats OpenVPN.
- ALPINA-LDAPS-CA : dédiée au certificat du contrôleur de domaine.

Paramètres choisis : RSA 2048, SHA-256, validité des CA de 3650 jours. La durée est un choix de laboratoire, distinct de l'exemple Studi (un an).

Pour LDAPS, les magasins Personnel de l'ordinateur et du service NTDS étaient initialement vides. Une demande de certificat PKCS#10 a été générée sur DC1 avec une clé privée machine non exportable, via le fournisseur Microsoft RSA SChannel Cryptographic Provider.

```powershell
certreq -new C:\request.inf C:\DC1-LDAPS.req
```

La CSR a été signée dans pfSense par ALPINA-LDAPS-CA : type Server Certificate, SHA-256, durée de 180 jours, SAN DNS DC1-GRE-SIEGE.ironman.test. Le certificat public de la CA et le certificat signé ont été transférés vers DC1. La clé privée de DC1 n'a pas été transférée.

```powershell
certutil -addstore Root "C:\ALPINA-LDAPS-CA.crt"
certreq -accept "C:\DC1-LDAPS-CERT.crt"
```

Le certificat apparaît dans le magasin Personnel de l'ordinateur, délivré à DC1-GRE-SIEGE.ironman.test par ALPINA-LDAPS-CA. La sortie de `certutil -v -store My` indique le fournisseur SChannel, une clé non exportable, des droits SYSTEM et Administrateurs et un test de chiffrement réussi. L'aptitude effective du certificat à servir LDAPS reste à confirmer.

![Certificat de DC1 installé](images/09-certificat-installe.webp)

*Le certificat est présent dans le magasin Personnel, mais cela ne valide pas le service LDAPS.*

## 2. Incident DNS pfSense — résolu

**Symptôme :** DNS Lookup sur pfSense ne résout pas DC1-GRE-SIEGE.ironman.test, alors que le serveur DNS AD répond depuis Windows 11.

**Diagnostic :**
- Ping de pfSense vers 10.10.10.10 réussi (résultat rapporté).
- Requête directe vers DC1 : NOERROR, adresse 10.10.10.10 (capture observée).
- Requête vers le résolveur local de pfSense : NXDOMAIN, SOA de la zone réservée test. (capture observée).

```sh
drill dc1-gre-siege.ironman.test @10.10.10.10
drill dc1-gre-siege.ironman.test @127.0.0.1
```

**Correction :** Services > DNS Resolver : Domain Override pour ironman.test vers 10.10.10.10, puis exception ciblée dans Custom Options afin de permettre la résolution du domaine interne sous .test.

```text
server:
    local-zone: "ironman.test." transparent
```

DNSSEC conservé actif ; aucun changement des paramètres DNS/DHCP des postes.

**Contre-test :** la requête vers 127.0.0.1 renvoie NOERROR, ANSWER: 1, adresse 10.10.10.10. Temps affiché : 4 ms. La résolution interne depuis pfSense est validée.

| Avant correction | Après correction |
|---|---|
| [![NXDOMAIN avant correction](images/12-dns-resolveur-nxdomain.webp)](images/12-dns-resolveur-nxdomain.webp) | [![NOERROR après correction](images/13-dns-resolu.webp)](images/13-dns-resolu.webp) |
| NXDOMAIN : aucune réponse A | NOERROR : adresse de DC1 retrouvée |

[Ouvrir les captures DNS en grand](images/README.md#diagnostic-et-correction-dns)

## 3. Incident LDAPS — ouvert

Le port 636 répond en TCP en local et depuis pfSense (tests rapportés). Un essai LDP local a été rapporté comme réussi après installation du certificat, mais n'a pas été confirmé par une capture ; les essais ultérieurs depuis pfSense échouent.

```sh
openssl s_client -connect DC1-GRE-SIEGE.ironman.test:636 -brief </dev/null 2>&1
openssl s_client -connect DC1-GRE-SIEGE.ironman.test:636 -tls1_2 -showcerts </dev/null 2>&1
```

Résultats observés : write:errno=54, no peer certificate available, handshake ayant lu 0 octet, Cipher is (NONE). TCP est accessible, mais TLS ne s'établit pas. La mention Verification: OK n'est pas une validation en l'absence de certificat reçu.

Sur DC1, consultation des derniers événements Schannel :

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'Schannel'
} -MaxEvents 5 | Format-List TimeCreated, Id, Message
```

Événement **36886**, processus lsass : absence d'informations d'identification serveur par défaut appropriées. Le certificat est présent, mais son utilisation effective par AD DS n'est pas confirmée ; la cause précise reste à déterminer.

![Échec de négociation TLS](images/14-tls-echec.webp)

*Le port est accessible en TCP mais la négociation TLS échoue avant réception du certificat.*

![Journal Schannel 36886](images/15-schannel-36886.webp)

*Événement Windows observé sur DC1 : la cause de l'absence d'informations d'identification serveur reste à identifier.*

**Point de reprise :** contrôler le certificat (validité, EKU Server Authentication 1.3.6.1.5.5.7.3.1, SAN, chaîne de confiance, usage de clé), puis refaire les tests LDP et TLS.

```powershell
certutil -store My
```

## 4. Suivi des travaux

- [x] Vérifier WAN/LAN pfSense.
- [x] Créer les deux CA.
- [x] Générer et signer la CSR de DC1 ; installer le certificat.
- [x] Diagnostiquer et corriger la résolution DNS pfSense.
- [x] Tester l'accessibilité TCP 636.
- [ ] Résoudre l'erreur Schannel 36886 et valider TLS/LDAPS depuis pfSense.
- [ ] Configurer et tester l'authentification AD (compte de service à privilèges limités, groupe VPN dédié).
- [ ] Remplacer le mot de passe administrateur pfSense par défaut (avertissement observé ; correction non confirmée).
- [ ] Configurer OpenVPN, les certificats utilisateurs et les règles de filtrage adaptées au LAB.
- [ ] Préparer le client nomade, exporter sa configuration et tester les accès autorisés/refusés.
- [ ] Vérifier les journaux et documenter les tests finaux.

Les résultats concernent exclusivement le laboratoire pédagogique. Aucun secret, fichier de clé privée, export de configuration sensible ni certificat n'est publié. [Les 16 captures authentiques de la séance](images/README.md) sont publiées, avec masquage des identifiants techniques non nécessaires. Les formulaires intermédiaires sont explicitement signalés ; les preuves manquantes ne sont pas inventées.

## Références techniques

- [Microsoft — Certificats LDAPS](https://learn.microsoft.com/fr-fr/windows-server/identity/ad-ds/configure-ldap-signing-certificates)
- [Netgate — DNS Resolver](https://docs.netgate.com/pfsense/en/latest/services/dns/resolver.html)
- [Netgate — OpenVPN](https://docs.netgate.com/pfsense/en/latest/vpn/openvpn/index.html)

[Retour au projet](../../README.md)
