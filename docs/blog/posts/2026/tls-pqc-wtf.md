---
title: "TLS, PQC, WTFFF"
authors:
  - vignemail1
date:
  created: 2026-12-04
  updated: 2026-12-04
tags:
  - crypto
categories:
  - crypto
---
# TLS, PQC, ML-KEM, ... WTFFF

Si comme moi vous n'arrivez pas à suivre...

Google Chrome drop le support des CA utilisant des clés ECDSA P-256 en mars 2027 : https://blog.google/security/keeping-https-connections-safe-in-chrome/

<!-- more -->

Je vais séparer quatre rôles souvent confondus — **échange de clés**, **authentification**, **chiffrement** et **format de certificat** — puis distinguer la sécurité théorique de la maturité réelle dans TLS.La compatibilité avec TLS dépend surtout du **rôle** : un algorithme peut être accepté pour signer un certificat mais interdit pour l’échange de clés, ou inversement. 
Je vais donc aussi préciser ce qu’il faut retirer immédiatement, progressivement, ou seulement planifier.

## Synthèse : quels algorithmes conserver, remplacer ou retirer ?

La règle essentielle est qu’**ils ne sont pas interchangeables**, car ils n’ont pas le même rôle :

```text
1. Échange de clés     : X25519, ECDHE, ML-KEM
   → construit le secret de session

2. Authentification    : RSA, ECDSA, ML-DSA
   → prouve l’identité du serveur ou de la CA

3. Chiffrement         : AES-128/AES-256, ChaCha20
   → protège les données de la session

4. Certificats         : X.509 classique ou MTC
   → transporte et authentifie les clés publiques
```

Ainsi, **ML-KEM ne remplace pas RSA/ECDSA dans les certificats**, et **ML-DSA ne remplace pas X25519 ou ML-KEM pour établir les clés de session**.

## Décision rapide

| Priorité | Éléments concernés | Action |
|---|---|---|
| **À retirer maintenant** | SSL, TLS 1.0/1.1, suites `TLS_RSA_WITH_*` à transport RSA statique, AES-CBC par défaut, DH/ECDH statique, RSA < 2048, SHA-1 | Désactiver, sauf exception legacy explicitement maîtrisée |
| **Échéance Chrome : 15 mars 2027** | Toute **clé de CA ECDSA P-256** dans une chaîne publique | Réémettre avec une nouvelle hiérarchie de CA |
| **Migration à planifier** | RSA, ECDSA, EdDSA, X25519/ECDHE utilisés seuls | Remplacement ou combinaison avec la PQC ; calendrier NIST : dépréciation après 2030, interdiction après 2035 dans son périmètre |
| **À conserver** | AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305 | Aucun retrait lié à la menace quantique |
| **À déployer maintenant si possible** | `X25519MLKEM768` avec TLS 1.3 | Bon compromis pour protéger les sessions contre « Harvest Now, Decrypt Later » |
| **À tester, pas encore généraliser sur le Web public** | ML-DSA dans TLS et MTC | Primitive ML-DSA fiable, mais écosystème TLS/PKI encore en déploiement |

---

## 1. RSA

RSA a deux usages très différents dans TLS :

- **transport de clé RSA** : le client chiffre le secret avec la clé publique du serveur — à retirer ;
- **signature RSA** : le certificat et la signature de la poignée de main authentifient le serveur — encore utilisable transitoirement.

| Variante | Taille de clé | Support TLS | Force classique | Fiabilité et décision |
|---|---:|---|---:|---|
| RSA-1024 et inférieur | ≤ 1024 bits de module | Ancien TLS | ≤ 80 bits | **À retirer immédiatement** |
| RSA-2048 | 2 048 bits | Transport et signature jusqu’à TLS 1.2 ; **signature seulement en TLS 1.3** | ~112 bits | Pas cassé classiquement, mais marge minimale et vulnérable à Shor |
| RSA-3072 | 3 072 bits | Idem | ~128 bits | Bon choix classique transitoire, notamment pour une nouvelle hiérarchie |
| RSA-4096 | 4 096 bits | Idem | > 128 bits | Compatible et robuste classiquement, mais plus lent et **toujours vulnérable au quantique** |

### TLS 1.3

TLS 1.3 a supprimé le transport RSA statique. RSA reste possible pour :

- la signature du certificat ;
- la signature `CertificateVerify`, normalement avec **RSA-PSS**.

Un certificat RSA ne détermine donc **pas** l’algorithme d’échange de clés : on peut avoir :

```text
X25519MLKEM768 + certificat RSA-3072 + AES-256-GCM
```

Cette session est hybride PQC pour la confidentialité, mais son authentification RSA reste classique.

**Décision :** retirer le **transport RSA**, pas nécessairement tous les certificats RSA immédiatement. Prévoir néanmoins leur migration : augmenter la taille de RSA ne le rend pas post-quantique.

Sources : [niveaux de sécurité NIST SP 800-57](https://nvlpubs.nist.gov/nistpubs/specialpublications/NIST.SP.800-57pt1r5.pdf), [TLS 1.3 — RFC 9846](https://www.rfc-editor.org/rfc/rfc9846.html).

---

## 2. X25519 et ECDHE

X25519 est un mécanisme **Diffie-Hellman sur courbe elliptique**, pas un algorithme de signature. En TLS, il est utilisé sous forme éphémère, ce qui apporte la confidentialité persistante.

| Algorithme | Tailles | Support TLS | Force classique | Fiabilité et décision |
|---|---|---|---:|---|
| **X25519** | Clés privée/publique : 32 octets ; secret : 32 octets | TLS 1.2 et 1.3 | ~128 bits | Fiable classiquement ; vulnérable à Shor s’il est utilisé seul |
| **ECDHE P-256** | Point public non compressé : 65 octets | TLS 1.2 et 1.3 | ~128 bits | Même statut |
| **ECDHE P-384** | Point public non compressé : 97 octets | TLS 1.2 et 1.3 | ~192 bits | Plus de marge classique, mais pas PQC |
| **`X25519MLKEM768`** | Part cliente : 1 216 octets | **TLS 1.3 uniquement** | Hybride : X25519 + ML-KEM niveau 3 | **Choix recommandé** |
| **`SecP256r1MLKEM768`** | Part cliente : 1 249 octets | TLS 1.3 | Hybride niveau 3 | Alternative standardisée |
| **`SecP384r1MLKEM1024`** | Part cliente : 1 665 octets | TLS 1.3 | Hybride niveau 5 | Marge supérieure, coût réseau accru |

Dans un hybride, le secret reste protégé tant qu’**au moins un des deux composants** demeure sûr.

> **Attention à l’annonce Chrome :** elle concerne les **clés des CA ECDSA P-256**, pas le groupe ECDHE P-256 utilisé pendant la poignée de main. Il n’est donc pas nécessaire de supprimer `secp256r1` ou `SecP256r1MLKEM768` uniquement à cause de cette annonce.

Les trois hybrides ci-dessus sont standardisés par la [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html).

**Décision :**

- conserver X25519/ECDHE temporairement pour la compatibilité ;
- préférer `X25519MLKEM768` ;
- ne pas considérer P-384 comme une protection quantique : P-256, P-384 et X25519 sont tous vulnérables à Shor lorsqu’ils sont seuls.

---

## 3. ECDSA

ECDSA sert à **signer**, notamment les certificats et les poignées de main TLS. La courbe utilisée pour ECDSA est indépendante de celle éventuellement utilisée pour ECDHE.

| Variante | Clé privée | Clé publique non compressée | Signature brute approximative | Force classique | Décision |
|---|---:|---:|---:|---:|---|
| **ECDSA P-256** | 32 octets | 65 octets | 64 octets, généralement ~70–72 en DER | 128 bits | **À retirer des clés de CA des chaînes Chrome avant le 15 mars 2027** |
| **ECDSA P-384** | 48 octets | 97 octets | 96 octets | 192 bits | Bon choix classique transitoire, compatible avec l’orientation CNSA 1.0 |
| **ECDSA P-521** | 66 octets | 133 octets | 132 octets | ~256 bits | Valide classiquement, mais pas nécessairement meilleur en pratique et toujours vulnérable au quantique |

ECDSA est pris en charge en TLS 1.2 et TLS 1.3, mais :

- en TLS 1.2, les suites sont nommées `TLS_ECDHE_ECDSA_WITH_*` ;
- en TLS 1.3, l’authentification est négociée séparément du chiffrement.

### Cas particulier Chrome

Pour vérifier l’exposition d’un site, il faut examiner la **clé publique `SubjectPublicKeyInfo` de chaque certificat de CA** dans la chaîne.

La ligne suivante ne suffit pas à conclure :

```text
Signature Algorithm: ecdsa-with-SHA256
```

Elle décrit la signature de l’émetteur, mais il faut inspecter le certificat de cet émetteur pour connaître sa courbe : `prime256v1`, `secp384r1`, etc.

Google recommande aussi de remplacer les clés P-256 des serveurs, mais l’exigence ferme annoncée porte sur les **clés de CA**. Voir l’[annonce Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/).

**Décision :** P-384 peut servir de solution transitoire, mais **aucune taille d’ECDSA n’est post-quantique**.

---

## 4. AES : distinguer l’algorithme du mode

AES est un chiffrement symétrique par blocs de **128 bits**. La taille de la clé et le mode opératoire sont deux choix distincts.

| Construction | Clé | TLS 1.2 | TLS 1.3 | Sécurité | Décision |
|---|---:|:---:|:---:|---|---|
| **AES-128-GCM** | 128 bits | Oui | Oui | 128 bits classiques | **Conserver** |
| **AES-256-GCM** | 256 bits | Oui | Oui | 256 bits classiques | **Conserver**, notamment pour davantage de marge quantique |
| **AES-128/256-CBC** | 128/256 bits | Oui | **Non** | Dépend surtout de l’intégration MAC/CBC | **Retirer par défaut** |
| **AES-128-CCM** | 128 bits | Oui | Oui | AEAD, surtout pour équipements contraints | Conserver uniquement si nécessaire |
| **AES-128-CCM-8** | 128 bits | Selon profil | Défini, mais non recommandé par l’IANA | Tag d’authentification court | Éviter |

### Pourquoi retirer CBC sans retirer AES ?

Le problème n’est pas la clé AES : c’est la construction historique de TLS avec CBC, généralement *MAC-then-encrypt*, exposée aux erreurs de padding et aux attaques par oracle lorsqu’elle est mal mise en œuvre.

Les recommandations IETF demandent d’éviter CBC sauf legacy avec `encrypt_then_mac`. Les suites TLS 1.2 recommandées utilisent **ECDHE et GCM** ; TLS 1.3 ne contient plus que des algorithmes AEAD. Voir la [RFC 9325](https://www.rfc-editor.org/rfc/rfc9325.html).

### AES face au quantique

Une recherche générique idéale avec Grover ramène théoriquement :

- AES-128 à environ **64 bits de travail quantique** ;
- AES-256 à environ **128 bits**.

Cela ne constitue pas une attaque pratique comparable à Shor contre RSA. **AES-128-GCM n’est donc pas à retirer d’urgence** ; AES-256-GCM offre simplement une meilleure marge à très long terme.

---

## 5. ML-KEM

ML-KEM est un **KEM**, normalisé par FIPS 203. Il établit un secret partagé ; il ne signe ni certificat ni message.

Tailles en octets, selon le [RFC 9936](https://www.rfc-editor.org/info/rfc9936/) :

| Variante | Clé publique | Clé privée développée | Ciphertext | Secret | Catégorie NIST | Appréciation |
|---|---:|---:|---:|---:|:---:|---|
| **ML-KEM-512** | 800 | 1 632 | 768 | 32 | **1**, comparable à AES-128 | Valide, moins de marge |
| **ML-KEM-768** | 1 184 | 2 400 | 1 088 | 32 | **3**, comparable à AES-192 | **Meilleur compromis général** |
| **ML-KEM-1024** | 1 568 | 3 168 | 1 568 | 32 | **5**, comparable à AES-256 | Marge maximale, messages plus volumineux |

Le secret fait toujours 32 octets, mais **cela ne signifie pas que les trois variantes ont la même sécurité**.

- **TLS 1.2 :** pas d’intégration standard générale.
- **TLS 1.3 :** utilisation recommandée sous forme hybride, notamment `X25519MLKEM768`.
- **Fiabilité :** primitive standardisée et considérée sûre, y compris face aux ordinateurs quantiques, sous réserve d’une implémentation correcte.

Référence : [NIST FIPS 203](https://csrc.nist.gov/Pubs/fips/203/final).

---

## 6. ML-DSA

ML-DSA remplace les **signatures RSA ou ECDSA**, pas le chiffrement ni l’échange de clés.

| Variante | Clé publique | Clé privée développée | Signature | Catégorie NIST | Appréciation |
|---|---:|---:|---:|:---:|---|
| **ML-DSA-44** | 1 312 octets | 2 560 octets | 2 420 octets | **2** | Niveau d’entrée |
| **ML-DSA-65** | 1 952 octets | 4 032 octets | 3 309 octets | **3** | **Bon choix général** |
| **ML-DSA-87** | 2 592 octets | 4 896 octets | 4 627 octets | **5** | Marge élevée, signatures volumineuses |

Les catégories ML-DSA ne correspondent pas toutes directement à AES : la catégorie 2 est notamment définie par rapport à la résistance aux collisions de SHA-256.

- **Primitive :** fiable et standardisée par [FIPS 204](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf).
- **Certificats X.509 :** identifiants standardisés.
- **TLS 1.2 :** non.
- **TLS 1.3 :** le [document d’intégration ML-DSA](https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/) reste un Internet-Draft à la date de cette synthèse.
- **Web public :** support navigateurs, CA, ACME, HSM et magasins de confiance encore insuffisamment généralisé.

**Décision :** ne pas considérer ML-DSA comme non fiable ; distinguer plutôt **primitive mature** et **déploiement TLS/PKI pas encore généralisé**.

---

## 7. MTC

**MTC — Merkle Tree Certificates — n’est pas un algorithme cryptographique autonome.**

C’est un format et une architecture de certificats qui :

- intègrent la journalisation transparente des émissions ;
- utilisent des arbres de Merkle et des preuves d’inclusion ;
- réduisent la quantité de signatures et de données transmises ;
- peuvent utiliser ML-DSA pour les signatures nécessaires.

| Propriété | Valeur |
|---|---|
| Taille de clé propre | **Aucune** : dépend de l’algorithme de signature utilisé |
| Niveau NIST propre | **Aucun** |
| Rôle | Authentification et format de certificat |
| TLS concerné | Principalement TLS 1.3 |
| État | Spécification IETF encore en évolution et déploiements d’interopérabilité |
| Fiabilité | Architecture prometteuse, mais **maturité opérationnelle différente de celle d’X.509 classique** |

MTC répond notamment au problème des chaînes ML-DSA volumineuses. Il ne remplace ni ML-KEM ni AES.

Référence : [spécification MTC de l’IETF](https://datatracker.ietf.org/doc/html/draft-ietf-plants-merkle-tree-certs).

---

## Compatibilités : exemples de piles complètes

| Pile | Statut | Ce qu’elle protège |
|---|---|---|
| `X25519 + certificat RSA-3072 + AES-128-GCM` | TLS 1.3 classique | Aucune protection PQC |
| `X25519MLKEM768 + certificat RSA-3072 + AES-256-GCM` | Déployable avec les bibliothèques compatibles | Session hybride PQC, authentification classique |
| `X25519MLKEM768 + chaîne ECDSA P-384 + AES-128-GCM` | Déployable selon la PKI | Session hybride PQC, authentification classique |
| `X25519 + certificat ML-DSA-65 + AES-256-GCM` | Support expérimental/contrôlé | Authentification PQC, mais échange de clés non PQC |
| `X25519MLKEM768 + ML-DSA/MTC + AES-256-GCM` | Cible PQC complète, écosystème en déploiement | Échange et authentification PQC |

Le chiffrement AES reste, dans tous ces exemples, indépendant du certificat et de l’échange de clés.

---

## Cible recommandée

### Pour un service HTTPS public aujourd’hui

```text
Protocole          : TLS 1.3
Échange préféré    : X25519MLKEM768
Fallback           : X25519 et/ou secp256r1 selon les clients
Chiffrement        : AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305
Certificats        : chaîne sans clé de CA P-256
Transition classique : RSA-3072 ou ECDSA P-384 selon la CA et les clients
TLS 1.2 legacy     : ECDHE + GCM uniquement
```

### Pour une PQC complète à terme

```text
Échange            : X25519MLKEM768
Authentification   : ML-DSA-65, probablement via MTC pour le Web public
Chiffrement        : AES-256-GCM pour une marge élevée
                   ou AES-128-GCM/ChaCha20-Poly1305 selon les besoins
```

Enfin, le calendrier [NIST IR 8547](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf) — dépréciation de RSA, ECDSA, EdDSA et ECDH après 2030, interdiction après 2035 dans les standards NIST — est une **trajectoire de migration**, pas une indication que ces algorithmes sont tous cassés aujourd’hui. Les retraits urgents sont surtout les modes et constructions legacy, ainsi que les chaînes de CA P-256 visées spécifiquement par Chrome.
