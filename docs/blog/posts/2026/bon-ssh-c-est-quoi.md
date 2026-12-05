---
title: "Les bons algo SSH"
authors:
  - vignemail1
date:
  created: 2026-12-05
  updated: 2026-12-05
tags:
  - crypto
categories:
  - crypto
---

# Algorithmes SSH : KEX, clés, chiffrement, MAC et sécurité quantique

Comprendre et bien choisir les algorithmes dans ses connexions SSH.

<!-- more -->

## 1. Comment lire les niveaux de sécurité

Les algorithmes SSH assurent plusieurs fonctions distinctes :

| Famille                              | Rôle                                                            | Exemples                                                                |
| ------------------------------------ | --------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **KEX** — Key Exchange               | Établir un secret de session partagé et authentifier le serveur | `curve25519-sha256`, `ecdh-sha2-nistp256`, `mlkem768x25519-sha256`      |
| **Host key / public-key algorithms** | Authentifier le serveur et, selon le cas, le client             | `ssh-ed25519`, `ecdsa-sha2-nistp256`, `rsa-sha2-256`                    |
| **Cipher**                           | Chiffrer le trafic                                              | `aes256-gcm@openssh.com`, `chacha20-poly1305@openssh.com`, `aes128-ctr` |
| **MAC**                              | Garantir l’intégrité lorsque le chiffrement n’est pas AEAD      | `hmac-sha2-256-etm@openssh.com`                                         |
| **Hash**                             | Empreintes, signatures, dérivation et intégrité                 | SHA-2, SHA-1, MD5                                                       |
| **Compression**                      | Compresser les données                                          | `none`, `zlib@openssh.com`                                              |

### Niveaux NIST post-quantiques

Les **catégories NIST** sont définies pour comparer la difficulté des attaques contre les algorithmes post-quantiques :

| Catégorie NIST | Référence de sécurité          | Interprétation simplifiée                              |
| -------------- | ------------------------------ | ------------------------------------------------------ |
| **1**          | Recherche de clé AES-128       | Environ 128 bits de sécurité classique                 |
| **2**          | Recherche de collision SHA-256 | Catégorie utilisée notamment pour certaines signatures |
| **3**          | Recherche de clé AES-192       | Environ 192 bits                                       |
| **4**          | Recherche de collision SHA-384 | Principalement pertinent pour les signatures           |
| **5**          | Recherche de clé AES-256       | Environ 256 bits                                       |

Pour RSA, DH et ECDSA, une « équivalence niveau NIST » est seulement une **comparaison de sécurité classique**, pas une certification post-quantique. Ces algorithmes restent vulnérables à l’algorithme de Shor.

### Légende

- 🔴 **Cassé ou obsolète** : à désactiver.
- 🟠 **Legacy / insuffisant** : pas nécessairement cassé immédiatement, mais déconseillé.
- 🟡 **Sûr actuellement contre un ordinateur classique**, mais pas contre un grand ordinateur quantique.
- 🟢 **Conçu pour résister aux attaques classiques et quantiques**, dans la limite de son niveau de sécurité et de son implémentation.

> Aucun algorithme ne rend SSH « absolument sûr » : implémentation, générateur aléatoire, taille des clés, vérification de l’empreinte du serveur et protection des clés privées restent essentiels.

---

## 2. Échange de clés — KEX

Le KEX détermine notamment la résistance à l’enregistrement du trafic aujourd’hui pour un déchiffrement futur : **harvest now, decrypt later**.

| Algorithme                                  |                   Sécurité classique approximative | NIST PQ                      | Évaluation                                                                           |
| ------------------------------------------- | -------------------------------------------------: | ---------------------------- | ------------------------------------------------------------------------------------ |
| `diffie-hellman-group1-sha1`                |                   Très faible, DH 768 bits + SHA-1 | —                            | 🔴 Cassable avec des moyens réalistes ; obsolète                                     |
| `diffie-hellman-group14-sha1`               |                     DH 2048 bits, environ 112 bits | —                            | 🔴/🟠 Obsolète à cause de SHA-1 et du niveau de clé ; désactiver                     |
| `diffie-hellman-group14-sha256`             |                                   Environ 112 bits | —                            | 🟠 Encore résistant classiquement, mais sous les 128 bits recommandés                |
| `diffie-hellman-group16-sha512`             |                     DH 4096 bits, environ 140 bits | —                            | 🟡 Correct classiquement, coûteux et vulnérable à Shor                               |
| `diffie-hellman-group18-sha512`             |                     DH 8192 bits, environ 192 bits | —                            | 🟡 Très coûteux, généralement sans intérêt face aux courbes elliptiques              |
| `ecdh-sha2-nistp256`                        | Environ 128 bits, comparable catégorie 1 classique | Non                          | 🟡 Bon choix classique, notamment en environnement NIST/FIPS                         |
| `ecdh-sha2-nistp384`                        | Environ 192 bits, comparable catégorie 3 classique | Non                          | 🟡 Bon niveau classique, vulnérable à Shor                                           |
| `ecdh-sha2-nistp521`                        |                                   Environ 256 bits | Non                          | 🟡 Niveau classique élevé, vulnérable à Shor                                         |
| `curve25519-sha256`                         |                                   Environ 128 bits | Non                          | 🟡 Excellent choix classique, rapide ; vulnérable à Shor                             |
| `sntrup761x25519-sha256` / variante OpenSSH |                Hybride, objectif au moins 128 bits | **Non standardisé NIST**     | 🟢 Hybride post-quantique ; protection même si l’une des deux composantes reste sûre |
| `mlkem768x25519-sha256`                     |                        Hybride ML-KEM-768 + X25519 | ML-KEM-768 : **catégorie 3** | 🟢 Choix privilégié lorsqu’il est pris en charge                                     |
| KEX fondé sur ML-KEM-512                    |                             Variable selon hybride | **Catégorie 1**              | 🟢 Post-quantique, niveau minimal                                                    |
| KEX fondé sur ML-KEM-1024                   |                             Variable selon hybride | **Catégorie 5**              | 🟢 Niveau élevé, avec davantage de coût                                              |

### Points importants

- **DH, ECDH et X25519 sont tous cassables par Shor** sur un ordinateur quantique suffisamment puissant.
- Les KEX hybrides combinent un mécanisme post-quantique et un mécanisme classique. Ils sont préférables à un mécanisme PQ seul pendant la transition.
- **ML-KEM** est standardisé par **NIST FIPS 203**. Le nom exact du KEX SSH et sa disponibilité dépendent du client, du serveur et de leur version.
- `mlkem768x25519-sha256` est notamment pris en charge par les OpenSSH récents ; `sntrup761x25519-sha256@openssh.com` est une solution hybride plus ancienne, mais **NTRU Prime n’est pas un algorithme standardisé par le NIST**.

**Recommandation :**

1. KEX hybride ML-KEM + X25519 si disponible des deux côtés ;
2. sinon `sntrup761x25519-sha256@openssh.com` ;
3. à défaut `curve25519-sha256`, en sachant qu’il ne protège pas contre le déchiffrement quantique différé ;
4. pour une conformité classique NIST/FIPS : ECDH NIST P-256 ou P-384 selon la politique applicable.

---

## 3. Clés du serveur et authentification par clé publique

Ces algorithmes authentifient les machines ou les utilisateurs. Ils ne chiffrent pas directement le flux SSH.

| Algorithme                       |              Niveau classique approximatif | Quantique               | Évaluation                                                           |
| -------------------------------- | -----------------------------------------: | ----------------------- | -------------------------------------------------------------------- |
| `ssh-dss`                        |    DSA limité à 1024 bits, environ 80 bits | Cassable par Shor       | 🔴 Obsolète                                                          |
| `ssh-rsa`                        | Dépend de la clé RSA, mais signature SHA-1 | Shor + faiblesses SHA-1 | 🔴 Nom d’algorithme obsolète ; à ne pas confondre avec RSA lui-même  |
| `rsa-sha2-256` avec RSA 1024     |                            Environ 80 bits | Shor                    | 🔴 Clé trop petite                                                   |
| `rsa-sha2-256/512` avec RSA 2048 |                           Environ 112 bits | Shor                    | 🟠 Acceptable seulement pour compatibilité ou politique l’autorisant |
| `rsa-sha2-256/512` avec RSA 3072 |                           Environ 128 bits | Shor                    | 🟡 Recommandé si RSA est nécessaire                                  |
| RSA 4096 + SHA-2                 |                       Environ 140–150 bits | Shor                    | 🟡 Correct, mais pas 256 bits et souvent plus coûteux                |
| `ecdsa-sha2-nistp256`            |                           Environ 128 bits | Shor                    | 🟡 Bon choix classique, adapté aux contraintes NIST                  |
| `ecdsa-sha2-nistp384`            |                           Environ 192 bits | Shor                    | 🟡 Niveau classique élevé                                            |
| `ecdsa-sha2-nistp521`            |                           Environ 256 bits | Shor                    | 🟡 Niveau classique élevé                                            |
| `ssh-ed25519`                    |                           Environ 128 bits | Shor                    | 🟡 Excellent choix OpenSSH classique                                 |
| `ecdsa-sk-*`, `ssh-ed25519-sk`   |           Dépend de la courbe sous-jacente | Shor                    | 🟡 Apporte surtout une protection par clé matérielle/FIDO2           |

### RSA : le nom de l’algorithme compte

Une clé RSA peut rester utilisable avec :

- `rsa-sha2-256` ;
- `rsa-sha2-512`.

Le rejet de `ssh-rsa` concerne principalement les **signatures SHA-1**, pas automatiquement toutes les clés RSA.

### Ed25519, ECDSA et NIST

- **Ed25519** est très approprié techniquement, mais ce n’est pas une courbe NIST et son acceptation FIPS dépend du produit et du module cryptographique validé.
- **ECDSA P-256/P-384** est souvent préférable dans un environnement imposant les algorithmes NIST.
- Les signatures post-quantiques **ML-DSA** et **SLH-DSA**, standardisées respectivement par FIPS 204 et FIPS 205, ne sont pas encore des noms d’algorithmes SSH universellement déployés. Leur disponibilité doit être vérifiée produit par produit.

> La transition post-quantique du KEX est prioritaire pour empêcher le déchiffrement rétroactif. Les clés d’authentification doivent également migrer, mais un attaquant doit généralement pouvoir usurper l’identité au moment de la connexion.

---

## 4. Chiffrement du trafic — Ciphers

Les algorithmes symétriques sont principalement menacés par **Grover**, qui réduit idéalement la recherche exhaustive d’une clé de \(n\) bits à environ \(2^{n/2}\) opérations quantiques. AES-256 ou ChaCha20 avec clé de 256 bits conserve donc une marge confortable.

| Cipher                                   | Sécurité classique                              | Face au quantique                                  | Évaluation                                                          |
| ---------------------------------------- | ----------------------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------- |
| `3des-cbc`                               | 112 bits théoriques, bloc de 64 bits            | Faible marge et attaques pratiques liées au bloc   | 🔴 Obsolète, notamment Sweet32                                      |
| `blowfish-cbc`                           | Bloc de 64 bits                                 | Grover + problèmes de bloc                         | 🔴 Obsolète                                                         |
| `cast128-cbc`                            | Ancien, bloc de 64 bits                         | Idem                                               | 🔴 À désactiver                                                     |
| `arcfour`, `arcfour128`, `arcfour256`    | RC4, biais exploitables                         | Ne le rend pas acceptable                          | 🔴 Cassé                                                            |
| `aes128-cbc`, `aes192-cbc`, `aes256-cbc` | AES reste solide, mais CBC est fragile dans SSH | AES-256 garde une bonne marge                      | 🟠 Mode déconseillé ; préférer AEAD ou CTR+EtM                      |
| `aes128-ctr`                             | 128 bits                                        | Environ 64 bits contre une recherche Grover idéale | 🟡 Correct classiquement, mais pas idéal pour une très longue durée |
| `aes192-ctr`                             | 192 bits                                        | Environ 96 bits contre Grover                      | 🟡 Rarement nécessaire                                              |
| `aes256-ctr`                             | 256 bits                                        | Environ 128 bits contre Grover                     | 🟢 Bon choix avec MAC SHA-2 EtM                                     |
| `aes128-gcm@openssh.com`                 | AEAD, clé 128 bits                              | Marge quantique réduite                            | 🟡 Excellent classiquement                                          |
| `aes256-gcm@openssh.com`                 | AEAD, clé 256 bits                              | Environ 128 bits contre Grover                     | 🟢 Recommandé                                                       |
| `chacha20-poly1305@openssh.com`          | AEAD, clé 256 bits ; tag Poly1305 de 128 bits   | Bonne marge quantique                              | 🟢 Recommandé avec OpenSSH à jour                                   |
| `none`                                   | Aucun chiffrement                               | Aucun                                              | 🔴 Interdit sauf usage de diagnostic très particulier               |

### CBC, CTR et GCM

- **AES-CBC** ne signifie pas qu’AES est cassé : c’est la construction et son interaction avec SSH qui posent problème.
- **AES-CTR ne fournit aucune intégrité seul** : il faut un MAC solide, idéalement en mode **Encrypt-then-MAC**.
- **AES-GCM et ChaCha20-Poly1305 sont AEAD** : ils assurent confidentialité et intégrité, donc aucun MAC SSH séparé n’est nécessaire.
- Les versions anciennes de ChaCha20-Poly1305 et AES-GCM ont été concernées par l’attaque **Terrapin**. La correction passe par une mise à jour et le **strict KEX**, pas simplement par un changement d’algorithme.

---

## 5. Intégrité — MAC

À utiliser uniquement avec les chiffrements non-AEAD comme AES-CTR.

| MAC                             | Évaluation                                                                                               |
| ------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `hmac-md5`, `hmac-md5-96`       | 🔴 Obsolète                                                                                              |
| `hmac-sha1`, `hmac-sha1-96`     | 🟠 À désactiver par politique ; HMAC-SHA-1 n’est pas cassé comme les signatures SHA-1, mais reste legacy |
| `hmac-sha2-256`                 | 🟡 Solide, mais préférer sa variante EtM                                                                 |
| `hmac-sha2-512`                 | 🟡 Solide, mais préférer sa variante EtM                                                                 |
| `hmac-sha2-256-etm@openssh.com` | 🟢 Recommandé                                                                                            |
| `hmac-sha2-512-etm@openssh.com` | 🟢 Recommandé                                                                                            |
| `umac-64@openssh.com`           | 🟠 Tag de 64 bits, marge de falsification insuffisante pour une nouvelle configuration                   |
| `umac-128@openssh.com`          | 🟡 Correct, mais HMAC-SHA-2 EtM est généralement préféré                                                 |
| `umac-128-etm@openssh.com`      | 🟡 Correct, alternative rapide                                                                           |

**EtM — Encrypt-then-MAC** protège mieux la négociation et le traitement des paquets que l’ancien modèle MAC-then-encrypt.

Avec AES-GCM ou ChaCha20-Poly1305, le paramètre `MACs` ne gouverne pas l’intégrité de ces chiffrements.

---

## 6. Fonctions de hachage

| Hash                  | État                                                                                  |
| --------------------- | ------------------------------------------------------------------------------------- |
| **MD5**               | 🔴 Collisions pratiques ; ne pas utiliser pour des signatures ou une authentification |
| **SHA-1**             | 🔴 Collisions pratiques ; signatures `ssh-rsa` obsolètes                              |
| **SHA-224**           | Moins utilisé dans SSH ; niveau limité                                                |
| **SHA-256**           | 🟢 Recommandé pour les usages classiques                                              |
| **SHA-384 / SHA-512** | 🟢 Recommandés selon l’algorithme associé                                             |

Une empreinte de clé affichée en SHA-256 aide à vérifier manuellement le serveur. Elle ne remplace toutefois pas une gestion fiable des `known_hosts`, des certificats SSH ou d’une autorité de certification.

---

## 7. Configuration OpenSSH de référence

Exemple pour des systèmes récents, à adapter après vérification des algorithmes réellement disponibles :

```sshconfig
Host *
    KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha256@openssh.com,curve25519-sha256
    HostKeyAlgorithms ssh-ed25519,rsa-sha2-512,rsa-sha2-256
    PubkeyAcceptedAlgorithms ssh-ed25519,rsa-sha2-512,rsa-sha2-256

    Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes128-ctr
    MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com

    Compression no
```

Précautions :

- Une liste contenant uniquement des algorithmes inconnus peut empêcher la connexion.
- `HostKeyAlgorithms` sélectionne l’algorithme de signature ; cela ne transforme pas une petite clé RSA en clé sûre.
- Pour RSA, utiliser de préférence **au moins 3072 bits**.
- Dans un environnement FIPS, Ed25519, X25519, ChaCha20 ou un KEX hybride peuvent ne pas être autorisés par le module validé : suivre la politique du produit.

Commandes utiles :

```bash
# Algorithmes supportés par le client
ssh -Q kex
ssh -Q key
ssh -Q cipher
ssh -Q mac

# Configuration effectivement retenue pour une destination
ssh -G serveur.example.org | grep -Ei 'kexalgorithms|ciphers|macs|hostkeyalgorithms|pubkeyacceptedalgorithms'

# Voir la négociation
ssh -vv serveur.example.org

# Empreinte d'une clé
ssh-keygen -lf ~/.ssh/id_ed25519.pub
```

Côté serveur, vérifier la configuration avant rechargement :

```bash
sshd -t
sshd -T | grep -Ei 'kexalgorithms|ciphers|macs|hostkeyalgorithms|pubkeyacceptedalgorithms'
```

---

## 8. Politique recommandée

### Profil général OpenSSH

- **KEX** : hybride ML-KEM/X25519, puis SNTRUP/X25519, puis X25519.
- **Clés** : Ed25519 ; RSA-SHA2 3072+ ou ECDSA P-256/P-384 si nécessaire.
- **Chiffrement** : ChaCha20-Poly1305 ou AES-256-GCM ; AES-256-CTR + HMAC-SHA2-EtM en solution de repli.
- **Désactiver** : DSA, `ssh-rsa`, DH group1, SHA-1, MD5, RC4, 3DES, Blowfish, CBC et les tags 64/96 bits.
- Maintenir OpenSSH à jour afin de bénéficier notamment du **strict KEX**.

### Profil NIST/FIPS classique

- ECDH P-256 ou P-384 ;
- ECDSA correspondant ou RSA 3072+ avec SHA-2 ;
- AES-GCM ou AES-CTR avec HMAC-SHA-2 ;
- module cryptographique effectivement validé pour l’usage concerné.

### Profil résistant au déchiffrement quantique différé

- **KEX hybride ML-KEM + algorithme classique** ;
- AES-256-GCM, ChaCha20-Poly1305 ou AES-256-CTR + HMAC-SHA2-EtM ;
- rotation des clés et durée de validité limitée ;
- planification d’une migration des clés d’authentification vers des signatures post-quantiques ou hybrides lorsque l’écosystème SSH les prend en charge.

## En résumé

- **À supprimer immédiatement** : `ssh-dss`, `ssh-rsa`, DH group1, MD5/SHA-1, RC4, 3DES, Blowfish et CBC.
- **Sûrs aujourd’hui, mais pas post-quantiques** : X25519, ECDH/ECDSA, Ed25519 et RSA-SHA2.
- **Bons choix symétriques face au quantique** : clés de 256 bits — AES-256 ou ChaCha20.
- **Protection prioritaire contre le quantique** : KEX hybride avec **ML-KEM**, idéalement ML-KEM-768/X25519.
- **Meilleure configuration pratique** : algorithmes AEAD, HMAC-SHA2-EtM si nécessaire, clés Ed25519 ou RSA 3072+/ECDSA selon les contraintes, et logiciels à jour.

Références principales : **NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA), NIST SP 800-57**, ainsi que les **RFC 4253, 5656, 8709, 8731 et 9142** pour SSH.
