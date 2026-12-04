# Épisode 14 — VPN nomade OpenVPN et authentification Active Directory (V2)

**Sessions des 3 et 4 décembre 2026 — Formation AIS — VPN nomade opérationnel et testé dans le laboratoire**

[**Voir les 32 captures authentiques des deux séances**](images/README.md)

## Besoin et périmètre

Je reprends le laboratoire VMware du siège fictif d'ALPINA RETAIL pour permettre à un salarié nomade d'accéder à des ressources internes via OpenVPN sur pfSense. Le TP est adapté du cours Studi « Administrer des accès distants sécurisés (VPN) », pages 8 à 21. Le cours prévoit une authentification locale ; j'ai choisi une authentification Active Directory via LDAPS comme approfondissement. Le tunnel OpenVPN est opérationnel depuis le 4 décembre 2026, avec authentification AD via LDAPS et certificat individuel. Le test d'accès distant à GLPI et la supervision pfSense ont été réalisés sur un réseau extérieur simulé.

## Architecture

| Composant | Configuration observée |
|---|---|
| pfSense WAN (em0) | 10.50.10.128/24, DHCP, passerelle 10.50.10.2 |
| pfSense LAN (em1) | 10.10.10.1/24 |
| DC1 | 10.10.10.10 — DC1-GRE-SIEGE.ironman.test |
| Domaine AD | ironman.test — DC=ironman,DC=test |
| Tunnel VPN | 10.20.20.0/24 — client 10.20.20.2 |
| Transport VPN | UDP IPv4 1194 — AES-256-GCM observé |

```text
PC-TEST-GRE / Windows 11 (VMware NAT)
IP Ethernet : 10.50.10.129/24
IP VPN : 10.20.20.2
          |
          | OpenVPN / UDP 1194 / AES-256-GCM
          |
   WAN em0 : 10.50.10.128/24
        pfSense
   LAN em1 : 10.10.10.1/24
          |
     LAN 10.10.10.0/24
          +-- DC1 : 10.10.10.10 (AD DS, DNS, LDAPS TCP 636)
          +-- GLPI : 10.10.10.50 (HTTP)
```

Le test a été réalisé dans VMware, sans exposition sur Internet ni redirection de port sur la box physique.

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

La première CSR a été signée dans pfSense par ALPINA-LDAPS-CA. La vérification du 4 décembre a révélé un certificat de type utilisateur (EKU Client Authentication uniquement) et une durée réelle de 3650 jours, contrairement aux paramètres serveur et 180 jours initialement prévus. La correction est documentée plus bas. Le certificat public de la CA et le certificat signé ont été transférés vers DC1. La clé privée de DC1 n'a pas été transférée.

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

## 3. Incident LDAPS — échec initial le 3 décembre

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

## 4. Résolution du problème LDAPS — 4 décembre 2026

### Diagnostic et correction du certificat

```powershell
Get-ChildItem Cert:\LocalMachine\My |
Select-Object Subject, HasPrivateKey, NotAfter, EnhancedKeyUsageList |
Format-List
```

Le certificat initial comportait uniquement l'EKU Client Authentication (1.3.6.1.5.5.7.3.2). Sa clé privée existait, mais l'usage Server Authentication (1.3.6.1.5.5.7.3.1), requis pour LDAPS, était absent.

| Avant | Après |
|---|---|
| ![EKU incorrect](images/17-eku-client-incorrect.webp) | ![EKU corrigé](images/18-eku-serveur-corrige.webp) |
| Client uniquement | Authentification serveur présente |

La CSR existante a été signée à nouveau par ALPINA-LDAPS-CA : Server Certificate, SHA-256, 180 jours, nom DNS DC1-GRE-SIEGE.ironman.test. Le nouveau certificat expire le 2 juin 2027.

La commande `certreq -accept -machine` a échoué avec CRYPT_E_NOT_FOUND (0x80092004), probablement parce que la demande initiale avait déjà été traitée. Le certificat a alors été importé avec `certutil -addstore My`, puis associé à la clé privée existante avec `certutil -repairstore My "<empreinte SHA-1 du nouveau certificat>"`. Les contrôles ont confirmé HasPrivateKey=True et l'EKU serveur. L'ancien certificat n'a pas été supprimé, car la clé est partagée.

Après redémarrage de DC1, le contre-test OpenSSL a établi TLS 1.3 avec TLS_AES_256_GCM_SHA384. L'utilitaire signalait encore une erreur de confiance de la CA, car ce test ne spécifiait pas explicitement la CA interne. La configuration LDAP suivante sélectionne ALPINA-LDAPS-CA comme autorité de confiance.

![Négociation TLS établie](images/20-negociation-tls13.webp)

### Authentification LDAP et compte de service

| Paramètre pfSense | Valeur |
|---|---|
| Serveur d'authentification | ALPINA-AD-LDAPS |
| Hôte | DC1-GRE-SIEGE.ironman.test |
| Transport | SSL/TLS, TCP 636 |
| CA | ALPINA-LDAPS-CA |
| LDAP | version 3, recherche Entire Subtree |
| Base DN | DC=ironman,DC=test |
| Authentication Containers | OU=ALPINA-RETAIL |
| Bind | IRONMAN\svc_pfsense_ldap |
| Attribut utilisateur | sAMAccountName |
| Attribut groupe / appartenance | cn / memberOf |

Le compte de service AD est un compte dédié non administrateur prévu pour les recherches LDAP. Le premier test pfSense a échoué : Could not bind to LDAP server. Le diagnostic local avec LDP.exe sur le port 636, SSL activé, et un Simple Bind avec le compte de service a produit l'erreur LDAP 49, sous-code 773 : changement du mot de passe obligatoire.

La suppression de l'obligation de changer le mot de passe à la prochaine ouverture de session a permis un Simple Bind réussi avec le même mot de passe. Le test pfSense Diagnostics > Authentication a ensuite accepté test.gre.

| Avant | Après |
|---|---|
| ![Erreur 773](images/21-ldap-erreur-773.webp) | ![Bind réussi](images/22-ldap-bind-reussi.webp) |

![Authentification AD réussie depuis pfSense](images/23-authentification-ad.webp)

Le groupe global de sécurité GG_VPN_Users a été créé et test.gre ajouté (confirmation de l'opérateur). La requête étendue LDAP utilisée est :

```text
memberOf=CN=GG_VPN_Users,OU=GRE-SIEGE,OU=ALPINA-RETAIL,DC=ironman,DC=test
```

Le test positif après restriction a été confirmé ; le test négatif avec un utilisateur hors groupe reste à effectuer.

## 5. Configuration du VPN nomade

| Paramètre | Valeur |
|---|---|
| Serveur | ALPINA-VPN-NOMADE |
| Interface / port | WAN / UDP 1194 |
| Mode final | Remote Access (SSL/TLS + User Auth), TUN |
| Authentification | ALPINA-AD-LDAPS uniquement |
| CA / certificat serveur | ALPINA-VPN-CA / ALPINA-VPN-SERVER |
| Réseau tunnel / local | 10.20.20.0/24 / 10.10.10.0/24 |
| Routage | Split tunnel ; redirection de passerelle désactivée |
| Chiffrement proposé | AES-256-GCM, AES-128-GCM, CHACHA20-POLY1305 ; fallback AES-256-CBC |
| Digest / DH | SHA256 / 2048 bits |
| Certificat utilisateur | test.gre, RSA 2048, User Certificate |
| Contrôle CN et usage client | Strict User-CN Matching et Client Certificate Key Usage Validation activés selon confirmation opérateur |
| DNS transmis | 10.10.10.10, domaine ironman.test |
| Connexions simultanées | 10 |
| Compression / communication interclients | Compression non-stub refusée ; interclients désactivé |

L'assistant a créé une règle WAN UDP 1194. Une règle OpenVPN IPv4 autorise le réseau 10.20.20.0/24 vers 10.10.10.0/24 (protocole Any), selon la manipulation confirmée. L'état exact du blocage des réseaux privés sur WAN n'a pas été capturé ; aucune modification de cette option n'est revendiquée.

La clé TLS a été renouvelée avant l'export (confirmation opérateur), car une partie de l'ancienne clé était visible sur une capture non publiée. Le paquet openvpn-client-export 1.9.13 a été installé. Le profil de test.gre a été exporté au format inline Most Clients, puis importé dans OpenVPN Connect sur PC-TEST-GRE.

![Certificat client disponible pour export](images/27-export-certificat-client.webp)

## 6. Tests de bout en bout — 4 décembre 2026

Pour simuler le télétravail, la carte réseau de PC-TEST-GRE a été déplacée du LAN vers le NAT VMware (VMnet8). Son IP Ethernet est passée à 10.50.10.129/24, avec passerelle 10.50.10.2. Aucun test depuis Internet réel n'a été effectué.

| Test | Résultat |
|---|---|
| Client sur le réseau NAT | 10.50.10.129/24 |
| Ping DC1 avant VPN | 4 paquets perdus / 4 (100 %) |
| Ping DC1 avec VPN | 4 réponses / 4 (0 % de perte), 2 ms |
| Connexion OpenVPN | Securely Connected |
| Adresse virtuelle | 10.20.20.2 |
| Accès HTTP GLPI | Portail Self-Service affiché à 10.10.10.50/Helpdesk |
| Supervision serveur | test.gre, 1 client, AES-256-GCM |
| Compteurs pfSense au moment de la capture | 4,83 MiB envoyés / 217 KiB reçus |

![Ping avant et après connexion](images/29-ping-avant-apres.webp)

![Tunnel OpenVPN connecté](images/30-tunnel-connecte.webp)

![Accès GLPI depuis le poste nomade](images/31-glpi-via-vpn.webp)

![Session et chiffrement observés sur pfSense](images/32-supervision-openvpn.webp)

Le tunnel chiffre les échanges entre le client et pfSense. GLPI reste en HTTP ; HTTPS de bout en bout n'est pas validé. La capture ipconfig de l'adaptateur DCO n'affichait pas l'adresse VPN ; celle-ci est confirmée indépendamment dans OpenVPN Connect et Status > OpenVPN.

## 7. Bilan et limites

- [x] Création des CA, du certificat serveur VPN et du certificat utilisateur.
- [x] Correction DNS Unbound et de l'EKU du certificat LDAPS.
- [x] Négociation TLS et authentification AD depuis pfSense.
- [x] Correction du compte de service (LDAP 49 / 773).
- [x] Restriction de groupe : test positif.
- [x] Configuration OpenVPN et filtrage du réseau tunnel vers LAN.
- [x] Export du profil, installation du client, tunnel et tests d'accès.
- [x] Supervision du client dans pfSense.
- [ ] Test négatif d'un compte hors groupe VPN.
- [ ] Confirmer le remplacement du mot de passe administrateur pfSense par défaut (avertissement antérieur).
- [ ] Mettre GLPI en HTTPS ; prévoir révocation des certificats et rotation du compte de service selon les besoins.
- [ ] Vérifier ou remettre PC-TEST-GRE sur son réseau LAN d'origine après les tests.

**Bilan :** accès distant VPN fonctionnel dans le LAB, authentification centralisée et accès applicatif validés. Le TP Studi a été adapté à VMware/Windows 11 et à une authentification AD au lieu de comptes locaux, avec compléments de sécurité et de dépannage. Il ne s'agit pas d'une validation d'une infrastructure VPN de production.

Les [32 captures authentiques](images/README.md) couvrent les deux séances. Les secrets, clés privées, fichiers .ovpn et captures exposant la clé TLS sont exclus ; des zones non nécessaires sont recadrées ou masquées. Les manipulations uniquement confirmées oralement ou par message sont distinguées des preuves visibles.

## Références techniques

- [Microsoft — Certificats LDAPS](https://learn.microsoft.com/fr-fr/windows-server/identity/ad-ds/configure-ldap-signing-certificates)
- [Netgate — DNS Resolver](https://docs.netgate.com/pfsense/en/latest/services/dns/resolver.html)
- [Netgate — OpenVPN](https://docs.netgate.com/pfsense/en/latest/vpn/openvpn/index.html)

[Retour au projet](../../README.md)
