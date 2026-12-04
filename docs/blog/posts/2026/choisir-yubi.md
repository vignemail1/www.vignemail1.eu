---
title: "Yubikey"
authors:
  - vignemail1
date:
  created: 2026-12-03
  updated: 2026-12-03
tags:
  - crypto
categories:
  - crypto
---

# YubiKey — modes, protocoles, emplacements et échanges d’authentification

**Objectif :** comprendre ce qui se passe entre l’utilisateur, la YubiKey, ses identifiants ou emplacements de stockage, et le service qui demande une authentification.

<!-- more -->

> Les capacités exactes dépendent du modèle, du firmware, du transport USB/NFC et de la configuration. La gestion se fait principalement avec **YubiKey Manager** (`ykman`), un navigateur compatible WebAuthn, ou les outils PIV/OpenPGP.

---

## 1. Vue d’ensemble

Une YubiKey n’est pas un simple coffre contenant des mots de passe. Elle regroupe plusieurs **applications cryptographiques**, accessibles par différentes interfaces :

```mermaid
flowchart LR
    U[Utilisateur<br/>Présence tactile, PIN ou biométrie] --> K[YubiKey]

    K --> HID1[Interface HID clavier<br/>Yubico OTP, mot de passe statique]
    K --> HID2[Interface FIDO HID<br/>FIDO2, CTAP2, WebAuthn, U2F]
    K --> CCID[Interface carte à puce CCID<br/>PIV, OATH, OpenPGP]
    K --> NFC[NFC sur modèles compatibles<br/>NDEF, FIDO et applications ISO 7816]

    HID1 --> C1[Champ de saisie<br/>ordinateur ou téléphone]
    HID2 --> C2[Navigateur, système ou application]
    CCID --> C3[Agent OpenPGP, middleware PIV,<br/>Yubico Authenticator]
    NFC --> C4[Téléphone ou lecteur NFC]

    C1 --> S1[Service ou validateur OTP]
    C2 --> S2[Service WebAuthn/FIDO]
    C3 --> S3[Service TLS, SSH, VPN,<br/>signature ou chiffrement]
```

### Familles de fonctions

| Famille                         | Usage principal                                        | Type de secret                        | Vérification                             |
| ------------------------------- | ------------------------------------------------------ | ------------------------------------- | ---------------------------------------- |
| **Yubico OTP**                  | Mot de passe à usage unique Yubico                     | Secret AES partagé avec le validateur | YubiCloud ou serveur de validation privé |
| **OATH-HOTP**                   | Code basé sur un compteur                              | Secret partagé                        | Serveur connaissant le même secret       |
| **OATH-TOTP**                   | Code basé sur l’heure                                  | Secret partagé                        | Serveur connaissant le même secret       |
| **Mot de passe statique**       | Saisie automatique d’une chaîne fixe                   | Chaîne stockée sur la clé             | Comme un mot de passe classique          |
| **Challenge-réponse HMAC-SHA1** | Déverrouillage local, intégrations spécialisées        | Secret HMAC                           | Application locale ou serveur compatible |
| **FIDO U2F / CTAP1**            | Second facteur historique                              | Clé privée par service                | Service ou « Relying Party »             |
| **FIDO2 / CTAP2 / WebAuthn**    | Connexion sans mot de passe ou second facteur          | Clé privée par identifiant            | Service ou « Relying Party »             |
| **PIV**                         | Certificats, TLS, SSH, VPN, signature, connexion       | Clés privées et certificats           | Infrastructure PKI ou service compatible |
| **OpenPGP**                     | Signature, chiffrement et authentification OpenPGP/SSH | Clés privées OpenPGP                  | Logiciel OpenPGP ou SSH                  |

---

## 2. Les principaux modèles

| Série                         |                     Yubico OTP / OATH | FIDO U2F |                          FIDO2 |   PIV / OpenPGP | Particularité                                                  |
| ----------------------------- | ------------------------------------: | -------: | -----------------------------: | --------------: | -------------------------------------------------------------- |
| **YubiKey 5**                 |                                   Oui |      Oui |                            Oui |             Oui | Série la plus polyvalente                                      |
| **YubiKey 5 FIPS**            | Oui, selon la configuration certifiée |      Oui |                            Oui |             Oui | Firmware et fonctions figés pour une certification FIPS donnée |
| **Security Key by Yubico**    |                                   Non |      Oui |                            Oui |             Non | Spécialisée FIDO2/WebAuthn                                     |
| **YubiKey Bio**               |                                   Non |      Oui |                            Oui |             Non | Vérification locale par empreinte, selon le modèle             |
| **Anciennes YubiKey 4 / NEO** |                                   Oui |      Oui | Non ou partiel selon le modèle | Selon le modèle | Ne pas supposer la présence de FIDO2                           |
| **YubiHSM**                   |                                   Non |      Non |                            Non |             Non | HSM pour serveurs, pas une clé personnelle d’authentification  |

**Le format physique** — USB-A, USB-C, Lightning, NFC, Nano — ne détermine pas à lui seul les protocoles disponibles.

---

## 3. Modes USB et configuration de la clé

Sur une YubiKey 5, les grandes interfaces sont :

- **OTP** : émulation de clavier USB HID ;
- **FIDO** : FIDO U2F et FIDO2 ;
- **CCID** : carte à puce pour PIV, OATH et OpenPGP.

Ces interfaces peuvent être activées ou désactivées séparément avec YubiKey Manager.

```mermaid
flowchart TD
    A[YubiKey Manager ou ykman] --> B{Interface à configurer}

    B -->|OTP| C[Slots OTP 1 et 2]
    B -->|FIDO| D[FIDO2 et U2F]
    B -->|CCID| E[PIV, OATH et OpenPGP]

    C --> C1{Désactiver l'interface OTP ?}
    D --> D1{Désactiver l'interface FIDO ?}
    E --> E1{Désactiver l'interface CCID ?}

    C1 -->|Oui| C2[Les deux fonctions OTP deviennent inaccessibles]
    D1 -->|Oui| D2[FIDO2 et U2F deviennent inaccessibles]
    E1 -->|Oui| E2[PIV, OATH et OpenPGP deviennent inaccessibles]
```

> **Attention :** désactiver une interface ne supprime pas nécessairement les secrets. Elle peut toutefois rendre toutes les applications qui en dépendent inutilisables jusqu’à réactivation.

### NFC

NFC ne crée pas une deuxième YubiKey logique : il expose les mêmes applications selon le modèle et les capacités du téléphone ou du lecteur. Un service peut fonctionner en USB mais rencontrer des limitations logicielles en NFC.

---

## 4. Ce que contient réellement la YubiKey

Les « slots » ne constituent pas une mémoire unique. Chaque application possède sa propre organisation.

```mermaid
flowchart TD
    K[YubiKey] --> OTP[Application OTP]
    K --> FIDO[Application FIDO]
    K --> OATH[Application OATH]
    K --> PIV[Application PIV]
    K --> GPG[Application OpenPGP]

    OTP --> S1[Slot 1<br/>Appui court]
    OTP --> S2[Slot 2<br/>Appui long]

    FIDO --> F1[Clés non résidentes<br/>référencées par credential ID]
    FIDO --> F2[Identifiants découvrables<br/>resident keys]
    FIDO --> F3[PIN FIDO2 et compteur d'échecs]

    OATH --> O1[Comptes OATH nommés<br/>secrets et compteurs]

    PIV --> P1[9a : authentification]
    PIV --> P2[9c : signature]
    PIV --> P3[9d : déchiffrement/key management]
    PIV --> P4[9e : authentification de carte]
    PIV --> P5[82 à 95 : clés retirées<br/>selon le firmware]

    GPG --> G1[Clé de signature]
    GPG --> G2[Clé de chiffrement]
    GPG --> G3[Clé d'authentification]
```

### Identifiants à ne pas confondre

| Identifiant                             | Rôle                                               |                              Secret ? |
| --------------------------------------- | -------------------------------------------------- | ------------------------------------: |
| **Numéro de série**                     | Identification matérielle et gestion               |                                   Non |
| **Public ID Yubico OTP**                | Préfixe identifiant la configuration OTP           |                                   Non |
| **Private ID Yubico OTP**               | Identité contenue dans la partie chiffrée de l’OTP |                          Oui, protégé |
| **OATH issuer / account**               | Nom affiché du service et du compte                |                                   Non |
| **FIDO RP ID**                          | Domaine du service, par exemple `example.com`      |                                   Non |
| **FIDO credential ID**                  | Référence d’une credential                         | Non, mais sensible pour la vie privée |
| **FIDO user handle**                    | Identifiant opaque du compte utilisateur           |                                   Non |
| **Empreinte de certificat PIV/OpenPGP** | Identification d’une clé ou d’un certificat        |                                   Non |
| **Slot PIV/OpenPGP**                    | Emplacement logique d’une clé                      |                                   Non |

> Une clé privée FIDO, PIV ou OpenPGP générée sur la YubiKey est normalement **non exportable**. Les certificats publics et identifiants peuvent, eux, être lus ou publiés.

---

## 5. Yubico OTP

### Fonctionnement

Un appui sur le contact fait saisir par la clé :

1. un identifiant public ;
2. une partie chiffrée contenant notamment l’identité privée et des compteurs ;
3. un retour chariot, selon la configuration.

Le service transmet l’OTP à un serveur de validation : **YubiCloud** ou un validateur auto-hébergé provisionné avec le même secret AES.

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant K as YubiKey<br/>Slot OTP 1 ou 2
    participant C as Poste et application
    participant S as Service demandé
    participant V as Validateur YubiCloud ou privé

    U->>C: Saisit son identifiant et, si demandé, son mot de passe
    U->>K: Appui court ou long
    K->>K: Incrémente les compteurs et chiffre les données
    K->>C: Saisit Public ID + OTP comme un clavier
    C->>S: Envoie l'OTP avec la demande de connexion
    S->>V: Transmet l'OTP au validateur
    V->>V: Déchiffre, vérifie le secret, les compteurs et le rejeu
    V-->>S: Résultat valide, rejeté ou OTP déjà utilisé
    S-->>C: Autorise ou refuse la session
```

### Caractéristiques

- **Slot 1** : généralement provisionné pour YubiCloud en usine ;
- **Slot 2** : généralement libre ;
- le serveur doit partager le secret de validation ;
- les compteurs limitent le rejeu ;
- l’OTP ne lie pas cryptographiquement l’authentification au domaine visité.

**Conséquence :** un site de phishing peut potentiellement intercepter et réutiliser immédiatement un OTP. Yubico OTP est donc moins résistant au phishing que FIDO2.

---

## 6. OATH-HOTP et OATH-TOTP

Ces codes sont généralement consultés dans **Yubico Authenticator**, plutôt que saisis automatiquement par le contact métallique.

| Mode     | Variable évolutive                              | Risque particulier                                             |
| -------- | ----------------------------------------------- | -------------------------------------------------------------- |
| **HOTP** | Compteur                                        | Désynchronisation si des codes sont générés sans être utilisés |
| **TOTP** | Heure, généralement par périodes de 30 secondes | Horloge du téléphone/poste et serveur devant être cohérentes   |

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant A as Yubico Authenticator
    participant K as YubiKey<br/>Application OATH
    participant S as Service

    Note over U,S: Enrôlement initial
    S-->>U: QR code ou secret partagé
    U->>A: Ajoute le compte OATH
    A->>K: Enregistre le secret dans un compte OATH

    Note over U,S: Authentification
    U->>S: Saisit identifiant et mot de passe
    S-->>U: Demande le code OATH
    U->>A: Ouvre Yubico Authenticator
    A->>K: Demande le calcul du code
    K->>K: HMAC du compteur HOTP ou de la période TOTP
    K-->>A: Code à 6 ou 8 chiffres
    A-->>U: Affiche le code
    U->>S: Recopie le code
    S->>S: Calcule la valeur attendue avec le même secret
    S-->>U: Accepte ou refuse
```

Le secret est présent **sur la YubiKey et chez le serveur**.
La clé protège donc la copie locale, mais pas le secret stocké côté serveur.

Un code OATH reste susceptible d’être intercepté par phishing ou par un proxy en temps réel.

---

## 7. Mot de passe statique et challenge-réponse

### Mot de passe statique

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant K as YubiKey<br/>Slot OTP
    participant C as Champ de saisie
    participant S as Système

    U->>K: Appui sur le contact
    K->>C: Saisit toujours la même chaîne
    C->>S: Transmet la chaîne comme un mot de passe
    S->>S: Compare le mot de passe
```

Ce mode ne constitue **pas un OTP**. La chaîne peut être copiée, rejouée, enregistrée par un logiciel malveillant ou divulguée par le serveur. À éviter comme unique protection d’un compte important.

### Challenge-réponse HMAC-SHA1

```mermaid
sequenceDiagram
    participant C as Application locale
    participant K as YubiKey<br/>Slot challenge-réponse
    participant V as Vérificateur

    C->>K: Envoie un challenge
    K->>K: Calcule HMAC-SHA1 avec le secret du slot
    K-->>C: Renvoie la réponse
    C->>V: Utilise ou transmet la réponse
    V->>V: Vérifie la réponse attendue
```

Ce mode sert notamment à certaines intégrations de déverrouillage local. Il ne faut pas le confondre avec FIDO2 : sa sécurité dépend entièrement du logiciel et du protocole qui l’utilisent.

---

## 8. FIDO U2F, FIDO2 et WebAuthn

### Rôles

- **Navigateur ou système** : interface WebAuthn/CTAP ;
- **Relying Party (RP)** : service auquel l’utilisateur se connecte ;
- **RP ID** : domaine auquel la credential est liée ;
- **Origin** : origine web exacte vérifiée par le navigateur ;
- **Authenticator** : la YubiKey ;
- **Credential** : paire de clés et métadonnées associées à un compte ;
- **PIN ou biométrie** : déverrouillage local de la clé, jamais transmis comme secret au service.

### Enrôlement FIDO2

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant B as Navigateur ou système
    participant K as YubiKey FIDO2
    participant R as Service ou Relying Party

    U->>R: Demande l'ajout d'une clé
    R-->>B: Challenge aléatoire, RP ID et informations du compte
    B->>B: Vérifie l'origin et le contexte HTTPS
    B->>K: makeCredential avec les paramètres autorisés
    K-->>U: Demande de toucher et, si requis, PIN ou biométrie
    U->>K: Présence et/ou vérification utilisateur
    K->>K: Génère une paire de clés propre à cette credential
    K-->>B: Credential ID, clé publique et attestation éventuelle
    B->>R: Transmet la réponse d'enregistrement
    R->>R: Vérifie le challenge, l'origin, le RP ID et l'attestation si exigée
    R->>R: Associe la clé publique au compte
    R-->>U: Clé enregistrée
```

### Authentification FIDO2

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant B as Navigateur ou système
    participant K as YubiKey FIDO2
    participant R as Service ou Relying Party

    U->>R: Demande une connexion
    R-->>B: Challenge aléatoire et credentials autorisées
    B->>B: Contrôle l'origin et le RP ID
    B->>K: getAssertion avec challenge et RP ID
    K->>K: Recherche une credential correspondant au RP ID
    K-->>U: Demande de toucher et, si requis, PIN ou biométrie
    U->>K: Valide localement
    K->>K: Signe le challenge et les données du client
    K-->>B: Assertion signée et compteur éventuel
    B->>R: Transmet l'assertion
    R->>R: Vérifie la signature avec la clé publique enregistrée
    R->>R: Vérifie challenge, origin, RP ID et drapeaux UV/UP
    R-->>U: Session authentifiée
```

### Pourquoi FIDO2 résiste mieux au phishing ?

```mermaid
flowchart TD
    A[Credential enregistrée pour example.com] --> B{Origin actuelle}
    B -->|https://example.com| C[RP ID correspondant<br/>La clé peut signer]
    B -->|https://examp1e.com| D[RP ID différent<br/>La credential n'est pas utilisable]
    B -->|Proxy de phishing| E[Challenge et données d'origin ne correspondent pas<br/>L'authentification légitime échoue]
```

La sécurité repose sur le navigateur, l’origin, le RP ID, le challenge et la signature, et non sur la capacité de l’utilisateur à reconnaître visuellement le site.

### Credentials non résidentes et découvrables

| Type                                           | Fonctionnement                                                                                              | Usage                                                        |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| **Non résidente**                              | Le serveur conserve un `credential ID` permettant à la clé de retrouver ou dériver les éléments nécessaires | Second facteur ou U2F, stockage interne minimal              |
| **Découvrable**, anciennement « resident key » | La clé stocke une credential énumérable avec les informations nécessaires                                   | Connexion sans nom d’utilisateur, passkeys sur authenticator |

Le stockage des credentials découvrables est limité. Une credential non résidente ne doit pas être interprétée comme une clé privée lisible dans le `credential ID`.

### FIDO U2F

FIDO U2F/CTAP1 est le mécanisme historique de second facteur. Il ne fournit pas, à lui seul, les fonctions modernes de FIDO2 telles que les credentials découvrables et la vérification utilisateur par PIN.

---

## 9. PIV : carte à puce et certificats

PIV transforme la YubiKey en carte à puce cryptographique. La clé privée réalise la signature ; le certificat public peut être lu par le système.

| Slot      | Usage habituel                                     |
| --------- | -------------------------------------------------- |
| **9a**    | Authentification : connexion, VPN, SSH, TLS client |
| **9c**    | Signature numérique                                |
| **9d**    | Key management : déchiffrement                     |
| **9e**    | Authentification de la carte                       |
| **82–95** | Anciennes clés retirées, selon le firmware         |
| **F9**    | Attestation sur les firmwares compatibles          |

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant M as Middleware PIV ou SSH/TLS
    participant K as YubiKey PIV
    participant S as Serveur

    U->>M: Ouvre une connexion avec son identité
    M->>K: Lit le certificat du slot 9a
    K-->>M: Certificat public
    M->>S: Présente le certificat ou négocie son usage
    S-->>M: Challenge ou données à signer
    M-->>U: Demande le PIN PIV si nécessaire
    U->>M: Saisit le PIN
    M->>K: PIN et demande de signature avec le slot 9a
    K->>K: Vérifie le PIN et signe avec la clé privée
    K-->>M: Signature
    M->>S: Signature
    S->>S: Vérifie signature, certificat, chaîne PKI, validité et révocation
    S-->>U: Accès accordé ou refusé
```

### Secrets de gestion PIV

- **PIN** : autorise les opérations utilisateur ;
- **PUK** : permet de débloquer ou réinitialiser le PIN ;
- **clé de gestion** : protège les opérations d’administration, comme l’import ou la génération de clés.

Les compteurs d’échecs sont limités. Une mauvaise gestion du PIN, du PUK ou de la clé de gestion peut bloquer l’application.

---

## 10. OpenPGP

Une YubiKey compatible OpenPGP peut contenir trois sous-clés principales :

- **signature** ;
- **chiffrement** ;
- **authentification**, utilisable notamment avec SSH.

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant G as GPG ou agent SSH
    participant K as YubiKey OpenPGP
    participant S as Serveur ou destinataire

    U->>G: Demande une signature, un déchiffrement ou une connexion SSH
    G->>K: Demande l'opération avec la sous-clé appropriée
    K-->>U: Demande éventuelle du PIN ou du contact tactile
    U->>K: Autorise localement
    K->>K: Effectue l'opération sans exporter la clé privée
    K-->>G: Signature ou résultat cryptographique
    G->>S: Envoie la signature, la preuve SSH ou les données nécessaires
    S->>S: Vérifie avec la clé publique
    S-->>U: Résultat
```

OpenPGP utilise notamment un **PIN utilisateur** et un **PIN administrateur**, distincts du PIN FIDO2 et du PIN PIV.

---

## 11. PIN, biométrie, contact tactile et attestation

### Les secrets sont indépendants

| Protection                     | Portée                                                 |
| ------------------------------ | ------------------------------------------------------ |
| **PIN FIDO2**                  | Opérations FIDO2 exigeant une vérification utilisateur |
| **Biométrie YubiKey Bio**      | Vérification locale sur les modèles compatibles        |
| **PIN PIV**                    | Opérations PIV utilisateur                             |
| **PUK PIV**                    | Récupération du PIN PIV                                |
| **Clé de gestion PIV**         | Administration PIV                                     |
| **PIN utilisateur OpenPGP**    | Opérations OpenPGP courantes                           |
| **PIN administrateur OpenPGP** | Administration OpenPGP                                 |
| **Mot de passe OATH**          | Protection logique de l’accès à l’application OATH     |
| **Code d’accès OTP**           | Protection contre la modification d’un slot OTP        |

Modifier le PIN FIDO2 ne modifie donc pas le PIN PIV ou OpenPGP.

### Contact tactile et vérification utilisateur

- **User Presence — UP** : preuve qu’une personne est présente, généralement par contact tactile ;
- **User Verification — UV** : preuve supplémentaire par PIN ou biométrie ;
- **Contact pour PIV/OpenPGP** : politique configurable selon le slot et le firmware.

Un simple contact ne remplace pas nécessairement un PIN.

### Attestation

Lors de l’enrôlement FIDO ou de certaines opérations PIV, une attestation peut aider le service à vérifier le type ou l’origine de l’authenticator. Elle ne donne pas accès à la clé privée et n’est pas toujours exigée.

---

## 12. Comparaison des échanges

| Mode                   | La YubiKey renvoie                           | Ce que le serveur connaît                | Résistance au phishing                       |
| ---------------------- | -------------------------------------------- | ---------------------------------------- | -------------------------------------------- |
| Yubico OTP             | OTP variable                                 | Secret AES ou accès à un validateur      | Faible à moyenne                             |
| OATH-HOTP/TOTP         | Code court                                   | Secret OATH partagé                      | Faible à moyenne                             |
| Mot de passe statique  | Chaîne fixe                                  | Mot de passe ou son empreinte            | Faible                                       |
| HMAC challenge-réponse | Réponse HMAC                                 | Secret ou moyen de vérification          | Dépend de l’intégration                      |
| FIDO U2F/FIDO2         | Assertion signée, liée au RP et au challenge | Clé publique et credential ID            | Forte avec un navigateur compatible          |
| PIV                    | Signature avec clé privée du slot            | Certificat/clé publique et politique PKI | Forte si le protocole est correctement conçu |
| OpenPGP/SSH            | Signature ou résultat cryptographique        | Clé publique                             | Forte pour SSH correctement configuré        |

---

## 13. Comment choisir ?

```mermaid
flowchart TD
    A[Besoin d'authentification] --> B{Le service prend-il en charge WebAuthn/FIDO2 ?}

    B -->|Oui| C[Privilégier FIDO2]
    C --> C1[Connexion sans mot de passe<br/>ou second facteur résistant au phishing]

    B -->|Non| D{Le service utilise-t-il des certificats ?}
    D -->|Oui| E[PIV ou OpenPGP/SSH selon le service]
    D -->|Non| F{Propose-t-il OATH TOTP/HOTP ?}

    F -->|Oui| G[Utiliser OATH sur la YubiKey<br/>comme second facteur]
    F -->|Non| H{Yubico OTP est-il explicitement pris en charge ?}

    H -->|Oui| I[Configurer Yubico OTP et son validateur]
    H -->|Non| J[Ne pas détourner le mot de passe statique<br/>pour simuler une authentification forte]

    G --> K[Ajouter une deuxième clé de secours]
    C1 --> K
    E --> K
    I --> K
```

### Recommandation générale

1. **FIDO2/WebAuthn** lorsque disponible ;
2. **PIV ou OpenPGP/SSH** pour les environnements PKI et techniques compatibles ;
3. **OATH** comme solution de second facteur largement supportée ;
4. **Yubico OTP** lorsqu’un validateur Yubico est explicitement utilisé ;
5. éviter le **mot de passe statique** comme protection principale.

---

## 14. Exploitation et récupération

- Enregistrer **au moins deux clés** sur les comptes critiques.
- Conserver la clé de secours séparément de la clé quotidienne.
- Conserver les méthodes de récupération hors ligne et vérifier qu’elles ne contournent pas toute la sécurité.
- Ne pas réinitialiser FIDO, PIV, OpenPGP ou les slots OTP sans comprendre les conséquences.
- Prévoir la procédure de remplacement avant de bloquer un PIN ou de perdre la clé.
- Protéger les secrets OATH lors de l’enrôlement : un QR code initial contient généralement le secret partagé.
- Préférer des clés privées générées directement sur la YubiKey lorsque l’export n’est pas nécessaire.
- Pour PIV, sauvegarder séparément les informations administratives nécessaires : PIN, PUK et clé de gestion.
- Tester USB **et** NFC si les deux transports doivent être utilisés.
- Documenter quels comptes, slots et credentials sont concernés sans noter les secrets en clair.

> **Point essentiel :** une réinitialisation ou la perte de la YubiKey ne révoque pas automatiquement ses clés publiques sur tous les serveurs. Il faut également supprimer les credentials ou certificats côté services.
